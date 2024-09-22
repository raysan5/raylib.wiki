[VSCode](https://code.visualstudio.com/) is an excellent choice of code editor when it comes to raylib. Getting set up with a new VSCode project is easy.

## Raylib-Quickstart, the simple solution to get started quickly.
The quickstart is a cross platform template for all desktop platforms that will setup raylib automatically.

https://github.com/raylib-extras/raylib-quickstart

It works with many compilers on windows, linux and Mac OS. Works with makefiles, visual studio, and VSCode.

Simply follow the instructions in that link and you will be done, you do not need to use the rest of this document.

# Windows

> [!NOTE]
> Make sure you install Raylib from the official release binaries which you can find [here](https://github.com/raysan5/raylib/releases), rather
> than building Raylib from source (should work without changes on Windows if you install Raylib mingw release).

### Step 0

If you have not installed MinGW or W64DevKit yet, go [here](https://github.com/raysan5/raylib/wiki/Working-on-Windows#build-one-example-using-gccg) and follow instructions to set up C/C++ in your local machine. 

Additionally further steps assume that you have installed both `raylib` and `w64devkit` in `C:\raylib\` folder and your folder structure looks like this:

```
.
├── raylib
│   ├── CHANGELOG
│   ├── include
│   ├── lib
│   ├── LICENSE
│   ├── README.md
│   └── src
└── w64devkit
    ├── bin
    ├── COPYING.MinGW-w64-runtime.txt
    ├── Dockerfile
    ├── include
    ├── lib
    ├── libexec
    ├── README.md
    ├── share
    ├── src
    ├── VERSION.txt
    ├── w64devkit.exe
    ├── w64devkit.ini
    └── x86_64-w64-mingw32
```

Feel free to install differently but do the changes to the configuration files accordingly.
## Alternative Route: CMake
Clone [this repository](https://github.com/manuel5975p/raylib-cmake-template) and follow the steps outlined there.

### Step 1

Copy the VSCode folder (and all its contents) from raylib/projects/VSCode (from your installed directory) to your desired project location. These files can also be found [here](https://github.com/raysan5/raylib/tree/master/projects/VSCode).

> [!NOTE]
> You can use the [Zip Tool](https://kinolien.github.io/gitzip/) to download only the VSCode folder as a zip.

### Step 2

Make sure you set the proper paths to your local build of raylib in `c_cpp_properties.json` and `tasks.json`. These will be specific to your installation of raylib.

In `c_cpp_properties.json` make sure that `compilerPath` is correct:

```json
"includePath": [
  "C:/raylib/raylib/src/**",
  "${workspaceFolder}/**"
],
"compilerPath": "C:/raylib/w64devkit/bin/gcc.exe",
```

Similarly in `tasks.json` also you have to make this change for compile to occur.


#### Extra Configuration for Windows Subsystem for Linux Users

If you are on Windows and use [Windows Terminal](https://docs.microsoft.com/en-us/windows/terminal/) with the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about) as your default shell, you won't be able to debug or build your game with the default settings. That's because the build configuration will try to launch `cmd` to open a standard Windows shell which won't exists in your Linux distribution.

To make it work, edit `launch.json` in the `.vscode` folder so that the `externalConsole` property is `true` instead of `false`. 

> [!IMPORTANT]
> You need to make this change **twice** i.e. you should see `"externalConsole": true,` in both configurations.


### Step 3

Install the "C/C++" VSCode extension. (From Menu - **File > Preferences > Extensions**)

### Step 4

Try launching by using the "Debug" launch configuration in the Debug tab or press `F5`.

_or_

You can Build the game using **View > Command Palette** (or Ctrl + Shift + P),  Type **Run Task** and press **Enter**. And Select the **Build Debug** option. A game executable will be created in the project folder. You can see any error in the console

# Mac

### Step 0: Environment Configurations

Install brew, cmake and raylib, if you have not installed them yet.

1. Follow the instructions on [brew](https://brew.sh) to install brew.
2. Install CMake through: ```brew install cmake```
3. Install Raylib through : ```brew install raylib```


### Step 1: VS Code Extension Configuration

To make your life easier, it is best to use a combination of different extensions. Luckily, we can start this by installing this particular extension pack called [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack). It contains C/C++ utilities and CMake Tools.

<img width="805" alt="image" src="https://github.com/raysan5/raylib/assets/166855999/c85c2e46-6fff-41dc-b7ca-4b4fd734d88e">

You can read this article if you want to know more [CMake VScode Setup](https://github.com/gvcallen/CMake-VSCode-Tutorial)

### Step 2 : CMakeLists Setup

Assuming that you have a basic knowledge about CMakeLists, we will just briefly skim through process.<br>
If you have not modified anything to your homebrew install path, you will most likely find your raylib files in<br>
```
/opt/homebrew/opt/raylib/include
```
and dylib files in 
```
/opt/homebrew/opt/raylib/lib
```

First off, try to add the include files into your projects by:<br>
```
find_path(RL_INCLUDE_DIR NAMES raylib.h PATHS /opt/homebrew/opt/raylib/include)
include_directories(${RL_INCLUDE_DIR})
```
This will remove error squiggle lines from your files if you have tried to include raylib.h

Secondly, try to add the dylib library itself and link against it
```
find_library(RL_LIBRARY NAMES raylib PATHS /opt/homebrew/opt/raylib/lib)
```
Make sure you use target_link_libraries after you have use the add_executable
```
target_link_libraries($YOUR_PROJECT ${RL_LIBRARY})
```

### Step 3: Running the project

**Make sure you have a main.c or main.cpp file to test whether if everything is linking properly or not**

Press Ctrl+Shift+P to open up the command palette, and then search and select ```CMake: Configure```
<img width="858" alt="image" src="https://github.com/raysan5/raylib/assets/166855999/3dd0b7cd-aa58-4eb3-b8d7-2259e3dc299a">

After that, select the run button at the bottom of the screen (not the one at the top)
<img width="1438" alt="Run Target Button Image" src="https://github.com/raysan5/raylib/assets/166855999/cee4b10e-8f4d-4c1b-b592-55183e81196b">


