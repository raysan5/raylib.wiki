## Memory requirements

raylib requires some static memory allocated to store internal global data.

This table shows the specific requirements per module. Note that it does not consider the support libraries memory requirements, included libraries can require additional globals.

### raylib static memory requirements per module

module | data type | x64 memory (bytes) | x86 memory (bytes) | notes
------ | -------------- | :----------------: | :----------------: | ------------------
`rcore`    | `CoreData` | 3112 | 3096 | cross-platform window, input, time, storage data; adds to `PlatformData`
`rlgl`     | `rlglData` | 2736 | 2700 | OpenGL state, extensions and batching data
`rlsw`     | `sw_context_t` | 1896 | 1784 | software rasterizer context data
`rshapes`  | `Texture2D`, `Rectangle` | 36 | 36 | Texture and rec to map shapes, by default a white 3x3 pixel of the font atlas, to improve batching
`rtextures` | - | - | - | _no static memory required_
`rtext`     | `Font`, `int` | 52 | 44 | Default font and text line spacing
`rtext`     | `char buffer[]` | 18432 | 17920 | Static buffers required for immediate text management on multiple `Text*()` functions
`rmodels`  | - | - | - | _no static memory required_
`raudio`   | `AudioData` | 4096 | 3408 | Audio system, buffers and processors data; adds to `miniaudio` context data

`rcore` includes different modules depending on target platform, every platform module defines a `PlatformData` structure to contain the static memory requirements for that platform, size varyes by module.

### Platform modules requirements

_TODO: Complete table with missing `PlatformData` sizes_

module | data type | x64 memory (bytes) | x86 memory (bytes) | notes
------ | -------------- | :----------------: | :----------------: | ------------------
`rcore_desktop_glfw` | `PlatformData` | 16 | 8 | OS-dependant; adds to `GLFW` memory requirements
`rcore_desktop_sdl` | `PlatformData` | ... | ... | SDL required data; adds to `SDL` memory requirements
`rcore_desktop_rgfw` | `PlatformData` | ... | ... | adds to `RGFW` memory requirements
`rcore_desktop_win32` | `PlatformData` | ... | ... | window and input data
`rcore_web` | `PlatformData` | ... | ... | canvas data (id, size) and _GLFW window_ pointer, pixels buffer (software renderer)
`rcore_web_emscripten` | `PlatformData` | 80 | 74 | canvas id, glcontext pointer, pixels buffer (software renderer)
`rcore_drm` | `PlatformData` | ... | ... | ...
`rcore_android` | `PlatformData` | ... | ... | Android application and EGL display data
`rcore_memory` | `PlatformData` | 16 | 12 | Screen pixels buffer pointer and time frequency; adds to `rlsw`
