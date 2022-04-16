## Building raylib on Windows

## Simple Setup using Preamke
The fastest way to get a game setup on windows with MinGW or Visual Studio is to use premake.
See https://github.com/raylib-extras/game-premake for instructions

Or watch the video tutorial here

https://www.youtube.com/watch?v=oHIh01L6xQQ

#### Installing and building raylib via vcpkg

You can download and install raylib using the [vcpkg](https://github.com/Microsoft/vcpkg) dependency manager:

      git clone https://github.com/Microsoft/vcpkg.git
      cd vcpkg
      bootstrap-vcpkg.bat
      vcpkg integrate install
      vcpkg install raylib

*The raylib port in vcpkg is kept up to date by Microsoft team members and community contributors. If the version is out of date, please [create an issue or pull request](https://github.com/Microsoft/vcpkg) on the vcpkg repository.*

---

#### Installing and building raylib via conan

You can download and install raylib using the [conan](https://conan.io) dependency manager:

      https://docs.conan.io/en/latest/getting_started.html

*The raylib recipe in conan is kept up to date by conan team members and community contributors. If the version is out of date, please [create an issue or pull request](https://github.com/conan-io/conan-center-index) on the conan-center-index repository.*

---

You can either compile the [current repository](https://github.com/raysan5/raylib) or download the [tcc version](https://github.com/raysan5/raylib/releases/download/3.5.0/raylib_installer_v350.tcc.exe).

It is always recommended that you download a [release](https://github.com/raysan5/raylib/releases) as the repository is under constant development. 

raylib already comes with ready-to-use makefiles and CMake build system to compile source code, examples and templates. You can alternatively download the raylib [Windows Installer](https://github.com/raysan5/raylib/releases/download/3.5.0/raylib_installer_v350.tcc.exe).

The **raylib Windows Installer** comes with all the required tools to develop with raylib, those tools are:
 * C Compiler (TCC or MinGW) - To compile the code, it includes all required system libraries.
 * Notepad++ (preconfigured) - To edit code, it includes ready-to-use scripts to compile code and examples.
 * raylib library - Including, source, release, examples and templates.

If you want, you can use a different code editor (e.g. Visual Studio) or another compiler.

[@JeffM2510](https://github.com/jeffm2501) has made a guide to easy setup for visual studio using Premake. You can read the wiki page about it here.
https://github.com/raysan5/raylib/wiki/Easy-Raylib-Setup-for-Windows-with-Visual-Studio

[@rfaile313](https://github.com/rfaile313) has made a complete video tutorial for compiling raylib and setting up your first project that is IDE/Editor independent, meaning you can use any IDE or editor that you wish. 

You can watch the video here:

[![compiling raylib on windows using c youtube video](https://blogrudyfaile.files.wordpress.com/2021/02/compiling-raylib-on-windows.jpg)](https://youtu.be/HPDLTQ4J_zQ)

***

The instructions below are focused on compiling raylib using Notepad++ as the editor and TCC or MinGW as the compiler:

### Build raylib using Notepad++ script

Just open `raylib/src/raylib.h` source file on Notepad++ and execute (F6) the script `raylib_source_compile`

### Build raylib using make

Using MinGW make tool, just navigate from command line to `raylib/src/` folder and type:

    mingw32-make PLATFORM=PLATFORM_DESKTOP

By default raylib is compiled for OpenGL 3.3 Core backend; to compile for OpenGL 1.1 just type:

    mingw32-make PLATFORM=PLATFORM_DESKTOP GRAPHICS=GRAPHICS_API_OPENGL_11

## Building Examples

### Build example using Notepad++ script

Just open your example source file on Notepad++ and execute (F6) the script `raylib_compile_execute`

### Build ALL examples using make

Using MinGW make tool, just navigate from command line to `raylib/examples/` folder and type:

    mingw32-make PLATFORM=PLATFORM_DESKTOP