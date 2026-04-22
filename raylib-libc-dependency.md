raylib is a C library and inevitably it depends on some implementation of [C standard library (libc)](https://en.wikipedia.org/wiki/C_standard_library). 

While working on **raylib 3.0** I took some time to analyze that dependency in detail, no plans to remove it (maybe minimize it a bit) but I think it could be useful to have the knowledge where it is required.

### stdlib.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| rcore  | exit()          | TraceLog()        |

### stdio.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| rcore  | sprintf()       | TraceLog()        |
| rcore  | fprintf()       | SaveFileText()    |
| rcore  | fopen()<br>fseek()<br>fread()<br>fwrite()<br>fclose() | LoadFileData()<br>SaveFileData()<br>LoadFileText()<br>SaveFileText() |

### string.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| rcore      | strlen()   | GetFileNameWithoutExt()<br>GetDirectoryPath()<br>GetPrevDirectoryPath()<br>OpenURL()<br>InitEvdevInput()  |
| rcore      | strrchr()  | GetExtension()<br>EventThreadSpawn()  |
| rcore      | strcmp()   | IsGamepadName()    |
| rtext      | strcmp()   | TextIsEqual()      |
| rtext      | strcpy()   | TextAppend()<br>TextReplace()   |
| rtext      | strncpy()  | TextToUtf8()<br>TextReplace()   |
| rtext      | strcat()   | TextJoin()         |
| rtext      | strstr()   | *several funcs.*   |
| rtextures  | strlen()   | ImageTextEx()      |
| raudio     | strcmp()   | IsFileExtension()  |

### math.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| rmodels<br>rshapes<br>rcamera | sinf()<br>asinf()<br>cosf()<br>acosf()<br>sqrtf()<br>atan2f()  | *several funcs.*     |
| raymath   | sinf()<br>cosf()<br>acosf()<br>tan()<br>fabs()<br>sqrtf()<br>fminf()<br>fmaxf() | *several funcs.*     |
| rcore     | tan()<br>atan2()        | BeginMode3D(), InitVrSimulator()       |
| rtext     | sqrtf()                 | GenImageFontAtlas()   |

### stdarg.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| rcore  | va\_list, va\_start(), vsprintf(), va\_end()   | TraceLog()   |      
| rtext  | va\_list, va\_start(), vsprintf(), va\_end()   | TextFormat() |
                                                                                      

Considering the size of raylib, there is not much dependency on *libc*... that's an interesting consideration for embedded devices development where custom *libc* implementations could be used.