raylib is a C library and inevitably it depends on some implementation of [C standard library (libc)](https://en.wikipedia.org/wiki/C_standard_library). 

While working on **raylib 3.0** I took some time to analyze that dependency in detail, no plans to remove it (maybe minimize it a bit) but I think it could be useful to have the knowledge where it is required.

### stdlib.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| core                   | srand()         | InitTimer()      |
| core                   | abs()<br>rand()   | GetRandomValue() |
| core                   | atexit()        | InitKeyboard()<br>InitTerminal() |
| shapes                 | fabs()          | CheckCollisionCircleRec()<br>GetCollisionRec() |
| utils                  | exit()          | TraceLog()       |

### stdio.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| utils                  | sprintf()  | TraceLog()    |
| utils                  | fprintf()  | SaveFileText()    |
| utils                  | fopen()<br>fseek()<br>fread()<br>fwrite()<br>fclose() | LoadFileData()<br>SaveFileData()<br>LoadFileText()<br>SaveFileText() |

### string.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| core                   | strlen()   | GetFileNameWithoutExt()<br>GetDirectoryPath()<br>GetPrevDirectoryPath()<br>OpenURL()<br>InitEvdevInput()     |
| core                   | strrchr()  | GetExtension()<br>EventThreadSpawn()  |
| core                   | strcmp()   | IsGamepadName()  |
| text                   | strcmp()   | TextIsEqual()   |
| text                   | strcpy()   | TextAppend()<br>TextReplace()   |
| text                   | strncpy()  | TextToUtf8()<br>TextReplace()   |
| text                   | strcat()   | TextJoin()         |
| text                   | strstr()   | *several funcs.*     |
| textures               | strlen()   | ImageTextEx()      |
| raudio                 | strcmp()   | IsFileExtension()  |

### math.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| models, shapes, camera | sinf()<br>asinf()<br>cosf()<br>acosf()<br>sqrtf()<br>atan2f()              | *several funcs.*     |
| raymath                | sinf()<br>cosf()<br>acosf()<br>tan()<br>fabs()<br>sqrtf()<br>fminf()<br>fmaxf() | *several funcs.*     |
| core                   | tan()<br>atan2()                                                    | BeginMode3D(), InitVrSimulator()       |
| text                   | sqrtf()                                                          | GenImageFontAtlas()  |

### stdarg.h

| module | libc function   | raylib function   |
| :----: | --------------- | ----------------- |
| text   | va\_list, va\_start(), vsprintf(), va\_end()   | TextFormat() |
| utils  | va\_list, va\_start(), vsprintf(), va\_end()   | TraceLog()   |                                                                                            

Considering the size of raylib, there is not much dependency on *libc*... that's an interesting consideration for embedded devices development where custom *libc* implementations could be used.