# Build from Source — Quickstart

This guide gets you building and running Blender from source with minimal steps. It favors sane defaults and links to the official handbook for details.

## 1. Prerequisites (overview)
- Install a supported compiler/toolchain, CMake, Git, and Python as required by your OS. Ninja is recommended for fast builds.
- See official per-OS requirements:
  - Windows: https://developer.blender.org/docs/handbook/building_blender/#windows
  - macOS:   https://developer.blender.org/docs/handbook/building_blender/#macos
  - Linux:   https://developer.blender.org/docs/handbook/building_blender/#linux

## 2. Clone the repository
```
# Official Git repository
git clone https://projects.blender.org/blender/blender.git
cd blender

# If submodules are used, initialize them (safe to run):
git submodule update --init --recursive
```

## 3. Configure (CMake minimal defaults)
- Single-config generators (e.g., Ninja, Makefiles):
```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
```
- Multi-config generators (e.g., Visual Studio, Xcode): omit CMAKE_BUILD_TYPE at configure time and choose the config at build time (Release or RelWithDebInfo). See the handbook if unsure.

## 4. Build
- Single-config:
```
cmake --build build --parallel
```
- Multi-config (example: Release):
```
cmake --build build --config Release --parallel
```

## 5. Run from the build output
- Linux:
```
./build/bin/blender
```
- macOS:
```
build/bin/Blender.app/Contents/MacOS/Blender
```
- Windows (PowerShell or cmd):
```
.\build\bin\blender.exe
```

## 6. Verify
```
./build/bin/blender --version
```
(Use the platform-appropriate path as shown above.)

## 7. Brief per-OS notes
- Windows: Use the "x64 Native Tools Command Prompt for VS" or ensure your environment matches the selected generator. Visual Studio 2022 is recommended. If CMake reports missing precompiled libraries, follow the Windows section of the handbook to fetch platform libraries.
- macOS: Install Xcode Command Line Tools. On Apple Silicon, prefer arm64 builds and ensure Homebrew packages match your architecture. See the macOS section for codesigning/runtime notes.
- Linux: Install compiler toolchain and required dev packages per your distribution. Wayland/X11 dev headers and graphics drivers must be present. See the Linux section for package lists and distribution specifics.

## 8. Next steps
- Comprehensive build docs (advanced options, dependencies, platform libraries, IDE setup):
  https://developer.blender.org/docs/handbook/building_blender/
- Python API quickstart (scripting Blender):
  https://docs.blender.org/api/current/info_quickstart.html

## 9. See also
- Developer Documentation index: https://developer.blender.org/docs/
- Reference Manual: https://docs.blender.org/manual/en/latest/

Note
- If you prefer the platform helper scripts provided by this repository, see the handbook for the recommended workflows (e.g., update/fetch precompiled libraries, invoking CMake via the provided make/make.bat front-ends).
