# Prototyping Games with C/C++
## Reloading Game Code at Runtime
To increase productivity, a game developer is longing for making changes to the game and quickly observe the results.  
Modern game engines allow you to do just that, inside the editor window or deploy scripting languages to do the job

In this chapter you will learn how to inject newly built game code into your already running game, without any of the above.

**Note:**  
 Most of the code is omitted and only the important bits are shown. You may apply these steps to your game, as you see fit.
### Setup
For this purpose, a simple CMake configuration is required.  
You may choose any build system you like, however you will have to reproduce some of the steps explained.  
We will be using the library [SDL2](https://github.com/libsdl-org/SDL), to do the heavy lifting.


```cmake
# File: CMakeLists.txt
cmake_minimum_required(VERSION 3.1)

project(Shooter VERSION 0.1)

find_package(SDL2 CONFIG REQUIRED)

# Our App
add_executable(ShooterMain main.cc)
target_link_libraries(ShooterMain PRIVATE SDL2::SDL2)
target_compile_features(ShooterMain PRIVATE cxx_std_20)

# Our Game Code
add_library(Shooter SHARED shooter.cc)
target_link_libraries(Shooter PRIVATE SDL2::SDL2)
target_compile_features(Shooter PRIVATE cxx_std_20)
```

### Detecting when the game code is recompiled
To achieve this feat, we are creating a script to write the current time to a file called **.ts_comp**.
```cmake
# File: cmake/compilation_timestamp.cmake

string(TIMESTAMP time "%Y%M%d%H%M%S")
file(WRITE .ts_comp ${time})
```
And then call this script, once the build of our game code library has finished.
```cmake
# File: CMakeLists.txt 
add_custom_command(TARGET Shooter POST_BUILD
                    COMMAND ${CMAKE_COMMAND} -P "${CMAKE_CURRENT_SOURCE_DIR}/cmake/compilation_timestamp.cmake")
```

Next, we can add a function to ShooterMain, to read the current compilation timestamp.
```C++
static std::string GetCompilationTS() {
  std::ifstream ts_f(runtime->app_path + "\\.ts_comp");
  std::string ts;
  std::getline(ts_f, ts);
  return ts;
}

static bool CheckCompilationTS() {
  const auto current = GetCompilationTS();
  if (runtime->compilation_ts != current) {
    runtime->compilation_ts = current;
    return false;
  }
  return true;
}
```

### Loading the game code
Consider this main loop in your exectuable:
```C++
...

  auto ShooterLib = LoadLib();
  auto [Update, SetRuntime] = LoadLibF(ShooterLib);

  SetRuntime(runtime.get());

  Clear();
  Flush();

  while (!runtime->quit) {
    runtime->frame_start = SDL_GetTicks();

    if (!CheckCompilationTS()) {
      ShooterLib = LoadLib(ShooterLib);
      std::tie(Update, SetRuntime) = LoadLibF(ShooterLib);
      SetRuntime(runtime.get());
    }

    Clear();
    Update();
    WaitRemainingFrameTime();
    Flush();
  }
```
First we load our game code and its functions.
Here we use **SetRuntime** to pass over necessary components, like the renderer and the app window.  
**Update** is used to execute the game code.

Reloading the game code is performed, once the compilation timestamp has been changed.

### Exporting game code functions
To export functions from a shared library, they have to be marked accordingly.  
On Windows, the statement **__declspec(dllexport)** is required.
```C++
#define EXPORT __declspec(dllexport)

extern "C" {
EXPORT void SetRuntime(Runtime* runtime_) {
  runtime = runtime_;
  game_state = std::make_unique<GameState>();
  game_state->player_pos = {0.f, 0.f};
  game_state->player_velocity = 30.f;
}
EXPORT void Update() {
  HandleEvents();
  DrawPlayer(game_state->player_pos);
}
}
```
As you can see, the runtime is set with the one passed on by the exectuable.
In addition, the game state is reset to its default values.  
A nice addition would be to reload the old game state. This is something for you to figure out!

### Actually loading the game code
How to dynamically load the game code using SDL2:
```C++
static void* LoadLib(void* handle_old = nullptr) {
  if (handle_old) {
    SDL_UnloadObject(handle_old);
  }
  auto lib_load_path = runtime->app_path + DllNameLoaded;
  auto lib_built_path = runtime->app_path + DllName;

  std::remove(lib_load_path.c_str());
  std::rename(lib_built_path.c_str(), lib_load_path.c_str());


  auto result = SDL_LoadObject(lib_load_path.c_str());
  assert(result);

  return result;
}
```
Essentially, two files are used to hotload the game code:
- **DllName**: The file to overwrite, when building
- **DllNameLoaded**: The file to load into the game (unable to write to, while loaded)

Once a fresh copy of the game code is required, **DLLName** is renamed to **DllNameLoaded**.  
Continuing on, the exported functions are loaded:
```C++
using UpdateF = void (*)();
using SetRuntimeF = void (*)(Runtime*);

static std::pair<UpdateF, SetRuntimeF> LoadLibF(void* handle) {
  auto Update = (UpdateF)SDL_LoadFunction(handle, UpdateFName);
  auto SetRuntime = (SetRuntimeF)SDL_LoadFunction(handle, SetRuntimeFName);

  assert(SetRuntime);
  assert(Update);

  return std::make_pair(Update, SetRuntime);
}
```

At this stage you are free to adjust and rebuild game code, while the game executable is running.
