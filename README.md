# Blender

Blender is the free and open source 3D creation suite. It supports the entire 3D pipeline: modeling, rigging, animation, simulation, rendering, compositing, motion tracking, video editing, and more.

This repository contains the source code for Blender.

- Website: https://www.blender.org
- Manual: https://docs.blender.org/manual/en/latest/
- Developer docs: https://developer.blender.org/docs/
- Code review & bug tracker: https://projects.blender.org
- Developer forum: https://devtalk.blender.org

## Quick start

The recommended way to fetch libraries and large assets is via the convenience scripts. They will also ensure Git LFS data is present.

Linux and macOS:

```
# From the repository root
make update            # fetch submodules and Git LFS assets
make ninja developer   # fast developer build with Ninja
# At the end of the build the binary path is printed. Typically:
# ../build_<os>/bin/blender
```

Windows (from Developer Command Prompt for VS):

```
:: From the repository root
make.bat update
make.bat developer
:: The binary path is printed at the end of the build. Typically:
:: <build_dir>\bin\blender.exe
```

Run Blender after building:

```
# Linux/macOS
../build_<os>*/bin/blender

# Windows
<build_dir>\bin\blender.exe
```

For more build configurations, see below.

## Purpose and scope

- Provide a high‑performance, cross‑platform 3D creation application.
- Offer a rich Python API for automation, pipeline integration, and add‑ons.
- Maintain modular C/C++ libraries (geometry, rendering, UI, I/O, etc.) reusable across the codebase.

## Repository layout

- build_files/ – build system configuration, presets, and tooling
- doc/ – developer and API documentation sources
- source/ – main C/C++ sources
  - source/creator – application entry point
  - source/blender – core modules (DNA, BKE, BLI, editors, GPU, nodes, etc.)
- intern/ – internal libraries (Cycles, GHOST, guardedalloc, etc.)
- extern/ – bundled third‑party components
- scripts/, tools/, tests/ – utilities, developer tools, and test suites

## Prerequisites

- Git and Git LFS (recommended; `make update` will guide/fetch LFS data)
- CMake 3.10+
- A supported compiler
  - GCC 14.0+
  - Clang 17.0+
  - MSVC 2019 (16.9.16) or newer
- Optional: `ninja` for faster builds, `ccache` for faster rebuilds

## Building

Most users should use the Make/Ninja helpers. Advanced users can drive CMake directly.

### Convenience targets (Linux/macOS)

```
make update                  # sync code, submodules, and Git LFS assets
make ninja                   # use Ninja for faster builds
make developer               # developer-friendly options and tests
make release                 # enables all release options (CUDA/OptiX, etc.)
make lite                    # minimal feature set for fast builds
make headless                # no UI (for render farms / servers)
make bpy                     # build the Blender Python module (import bpy)
```

Targets can be combined, order is not important, e.g.:

```
make ninja developer
```

### Convenience targets (Windows)

```
make.bat update
make.bat ninja developer
```

### Manual CMake build

```
# Configure
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release

# Build (the install target creates a redistributable layout)
cmake --build build --target install -j

# Run
./build/bin/blender  # or build/bin/Blender.app/Contents/MacOS/Blender on macOS
```

Notes:
- Out‑of‑source builds are required (the build will fail if run in the source tree).
- On first configure, if Git LFS assets are missing you may need to run `make update` or `git lfs pull`.

## Running

Common command‑line usage examples:

```
# Start with factory settings
blender --factory-startup

# Render a single frame in background
blender -b file.blend -f 1

# Render an animation with specific output
blender -b file.blend -o //renders/frame_##### -F PNG -x 1 -s 1 -e 250 -a

# Run a Python script
blender --background --factory-startup --python my_script.py
```

Python module (built with `make bpy`):

```
python -c "import sys; sys.path.append('<build>/bin'); import bpy; print(bpy.app.version_string)"
```

## Architecture (high level)

```mermaid
graph TD
  subgraph UI[User Interface]
    ED[Editors]
    OUTLINER[Outliner]
    PROPS[Properties]
  end

  subgraph Core[Core]
    DNA[DNA (data definitions)]
    BKE[BKE (BlenKernel)]
    BLI[BLI (BlenLib)]
    NODES[Geometry/Shader Nodes]
    GPU[GPU Abstraction]
  end

  subgraph Engines[Render Engines]
    CYC[Cycles]
    EEV[EEVEE]
  end

  subgraph IO[I/O]
    IMG[Image/Video]
    GEO[OBJ/FBX/STL/...] 
    USD[USD/Alembic]
  end

  subgraph Sys[Platform]
    GHOST[GHOST (Windowing/Input)]
    PY[Embedded Python]
  end

  UI --> BKE
  BKE --> NODES
  NODES --> GPU
  BKE --> Engines
  Engines --> GPU
  BKE --> IO
  UI --> Engines
  Sys --> UI
  Sys --> BKE
```

## Testing

```
make test
```

Additional developer utilities are available via `make help` (formatting, static checks, docs generation, etc.).

## Contributing

Please read CONTRIBUTING.md for the development workflow, coding style, testing, and how to submit changes.

- Code review & issues: https://projects.blender.org
- Developer docs: https://developer.blender.org/docs/

## License

Blender as a whole is licensed under the GNU General Public License, Version 3. Individual files may have a different but compatible license.

See https://www.blender.org/about/license for details.
