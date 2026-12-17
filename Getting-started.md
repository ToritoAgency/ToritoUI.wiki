# Getting started

## Requirements

- Linux, or Windows with WSL
- CMake and a C++20 compiler
- Node.js 18 or newer, with npm
- nlohmann/json, OpenSSL, Lua 5.4, Capstone 5 and Unicorn 2
- A Torito source tree or an installed Torito package

Torito must be a version with `Engine::SetPauseOnCrash` that also keeps register writes made while paused.

## Build

```sh
cd web
npm ci
npm run build
cd ..
cmake -S . -B build -DTORITO_SOURCE_DIR=/path/to/Torito
cmake --build build -j3
```

## Start

```sh
./build/torito-ui
```

The first start asks you to choose a password in the terminal, 8 characters or more. Then open `http://127.0.0.1:8080/` and sign in. The browser stays signed in until you press **Sign out** or change the password. Stop the server with Ctrl+C.

| Option | Meaning |
| --- | --- |
| `--port N` | Listen on another port instead of 8080 |
| `--reset-password` | Choose a new password. This signs out every browser |
| `--vfs DIR` | Start with a folder as the [virtual file system](Virtual-file-system) |
| `--hooks DIR` | Keep your [Lua hook](Lua-hooks) overrides in this folder. Without it they are lost when the server stops |

## Load a program

On the load screen:

1. Choose the file or drop it on the box.
2. Add arguments if you need them, one per line.
3. Optionally change the folder and file name the program is copied to. The defaults are `%TEMP%` and `torito-ui-upload.exe`.
4. Optionally choose a [virtual file system](Virtual-file-system).
5. Tick **Pause on unpack** to stop when the program unpacks itself.
6. Press **Load binary**, then run.

There is no time limit. A program that never ends runs until you press stop.

Uploads are limited to 32 MB.
