![image](https://github.com/raysan5/raylib.com/blob/master/images/raylib_architecture_v6.0.png "raylib v6.0 architecture")

raylib is a highly modular library. Everything is contained within a small number of well defined, specific and self-contained modules, each organized according to its primary functionality (nicely avoiding the huge tree of recursive dependencies, typical of other C libraries).

raylib has **seven main modules**:
 - [`rcore`](https://github.com/raysan5/raylib/blob/master/src/rcore.c): Window / Graphic Context / Inputs management.
 - [`rlgl`](https://github.com/raysan5/raylib/blob/master/src/rlgl.h): Graphic API (OpenGL) wrapper and pseudo-OpenGL 1.1 translation layer.
 - [`rtextures`](https://github.com/raysan5/raylib/blob/master/src/rtextures.c): Textures / Image loading and management.
 - [`rtext`](https://github.com/raysan5/raylib/blob/master/src/rtext.c): Font data loading and text drawing.
 - [`rshapes`](https://github.com/raysan5/raylib/blob/master/src/rshapes.c): Basic 2D shapes drawing functions.
 - [`rmodels`](https://github.com/raysan5/raylib/blob/master/src/rmodels.c): 3D models loading and drawing.
 - [`raudio`](https://github.com/raysan5/raylib/blob/master/src/raudio.c): Audio device management and sounds / music loading and playing.

Those seven modules share a common header, named [`raylib.h`](https://github.com/raysan5/raylib/blob/master/src/raylib.h). All API functions are defined in that header, despite being internally divided into seven modules, so the user only needs to include `raylib.h` to access all of the raylib functionality. Other libraries often use a header for every module (so users can select the ones they include), but this complicates the dependencies. The simple approach that raylib adopts is just easier for novice (and expert) users.

Beyond the seven main modules that are described above, there is a small collection of additional modules that implement extra features:

 - [`raymath`](https://github.com/raysan5/raylib/blob/master/src/raymath.h): Vector2, Vector3, Matrix and Quaternion math related functions.
 - [`rlsw`](https://github.com/raysan5/raylib/blob/master/src/external/rlsw.h): Software renderer, implements a OpenGL 1.1+ pipeline
 - [`rcamera`](https://github.com/raysan5/raylib/blob/master/src/rcamera.h): 3D Camera system (free, 1st person, 3rd person, custom).
 - [`rgestures`](https://github.com/raysan5/raylib/blob/master/src/rgestures.h): Touch gesture detection and processing (Tap, Swipe, Drag, Pinch).
 - [`raygui`](https://github.com/raysan5/raygui): Simple IMGUI system with several controls for tools development.
 - [`rres`](https://github.com/raysan5/rres): Resource packaging file-format with some tools provided.

raylib extra modules are designed to be as decoupled as possible from the other modules. In fact, some modules can be used as standalone libraries, independently of raylib, including the `rlgl` ([example](https://github.com/raysan5/raylib/blob/master/examples/others/rlgl_standalone.c)) and `raudio` ([example](https://github.com/raysan5/raylib/blob/master/examples/others/raudio_standalone.c)) modules.

Most of the secondary modules (`raymath`, `rcamera`, `rgestures`, `raygui`, `rres`) can also be used as standalone libraries. They are distributed as configurable, single-file, header-only libraries, allowing them to be independently added to any project. Being header-only means that the file also contains function implementations. That can be extremely useful when you want to drop a library (a bunch of functions) into your codebase to provide specific functionality. However, creating a header-only module is not trivial, as the module must implement very specific functionality, while minimizing external dependencies and global variables. Simply put, it must be completely portable.

**NOTES**:
- *The `raymath` types, `rcamera` and `rgestures` modules are all compiled with raylib by default.*
- *When including modules like `raymath` alongside `raylib`, `raylib` should be included first, before other additional modules.*

raylib also uses some external libraries (most of which are included as single-file, header-only libraries), including the well known [stb libraries](https://github.com/nothings/stb) and [some other similar libraries](https://github.com/raysan5/raylib/tree/master/src/external).

Familiarity with the modules is essential for raylib proficiency. Refer to [the Cheatsheet](https://www.raylib.com/cheatsheet/cheatsheet.html) for a comprehensive summary.
