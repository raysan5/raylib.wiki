raylib relies on OpenGL as its main graphic API. Depending on the platform, raylib uses different versions of OpenGL by default, but it's possible to configure the desired OpenGL API backend on library compilation; just select the appropriate `#define` when compiling the [rlgl](https://github.com/raysan5/raylib/blob/master/src/rlgl.h) module.

All OpenGL API calls are contained in the rlgl module. This module works as a layer to the underlying graphic API. The selected OpenGL version can be configured in this module using `#define`s at compile time.

Here is a table with the different OpenGL configurations supported by raylib on the different platforms:

**NOTE: `PLATFORM_DESKTOP` fallbacks to `PLATFORM_DESKTOP_GLFW` by default!**

PLATFORM Flag | Platform/OS | OpenGL version | Notes
--- | :-------: | :-------: | ---
PLATFORM_MEMORY | - | `OpenGL Software` | Output to memory buffer
PLATFORM_DESKTOP_GLFW | Windows<br>Linux<br>macOS | `OpenGL 1.1`<br>`OpenGL 2.1`<br>`OpenGL 3.3`<br>_`OpenGL 4.3`_ | macOS does not support `OpenGL 4.3`
PLATFORM_DESKTOP_SDL | Windows<br>Linux<br>macOS | `OpenGL Software`<br>`OpenGL 1.1`<br>`OpenGL 2.1`<br>`OpenGL 3.3`<br>`OpenGL 4.3` | SDL2 and SDL3 supported
PLATFORM_DESKTOP_RGFW | Windows<br>Linux<br>macOS | `OpenGL Software`<br>`OpenGL 1.1`<br>`OpenGL 2.1`<br>`OpenGL 3.3`<br>`OpenGL 4.3` | Added on `raylib 5.5`
PLATFORM_DESKTOP_WIN32 | Windows | `OpenGL Software`<br>`OpenGL 1.1`<br>`OpenGL 2.1`<br>`OpenGL 3.3`<br>`OpenGL 4.3` | **NEW** on `raylib 6.0`. Win32 API implementation.
PLATFORM_ANDROID | Android | `OpenGL ES 2.0`<br>`OpenGL ES 3.0` | Supported from API level 21
PLATFORM_DRM | Linux kernel (native) | `OpenGL ES 2.0`<br>`OpenGL ES 3.0` | Runs graphics natively over kernel, no X11/Wayland windowing system required
PLATFORM_WEB | HTML5 (browser) | `WebGL 1.0 (OpenGL ES 2.0)`<br>`WebGL 2.0 (OpenGL ES 3.0)` | Requires emsdk for compilation, uses `libglfw.js` wrapper
PLATFORM_WEB_RGFW | HTML5 (browser) | `WebGL 1.0 (OpenGL ES 2.0)`<br>`WebGL 2.0 (OpenGL ES 3.0)` | Added on `raylib 5.5`. Requires `emsdk` for compilation
PLATFORM_WEB_EMSCRIPTEN | HTML5 (browser) | `OpenGL Software`<br>`WebGL 1.0 (OpenGL ES 2.0)`<br>`WebGL 2.0 (OpenGL ES 3.0)` | **NEW** on `raylib 6.0`. Requires `emsdk` for compilation, supports **software renderer on a 2d canvas**

Additional graphic backends potentially supported but not much tested: 

PLATFORM Flag | Platform/OS | OpenGL version | Notes
--- | :-------: | :-------: | ---
PLATFORM_DESKTOP | Windows | `OpenGL ES 2.0` | Support through two possible ways: <br> - `WGL_EXT_create_context_es2_profile` extension<br> - [ANGLE](https://github.com/google/angle) project
PLATFORM_DESKTOP | Linux | `OpenGL ES 2.0` | Support through: <br> - `GLX_EXT_create_context_es2_profile` extension
PLATFORM_ANDROID | Android | `OpenGL ES 3.0` | Check [Android support here](https://developer.android.com/about/dashboards/index.html).
PLATFORM_WEB | HTML5 (browser) | `WebGL 2.0` <br>`(OpenGL ES 3.0)` | `OpenGL ES 3.0` transformed to `WebGL 2.0` <br> on compilation (using `emscripten SDK`).

Please let me know if you require one of those backends to be implemented.

Additionally, I'm planning a new graphics backend: a simple 2D software renderer. I think it could be useful on some embedded platforms... still on design phase.
