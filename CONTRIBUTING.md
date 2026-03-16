# Contributing to Blender

Thank you for your interest in contributing! This document summarizes how to set up a development environment, coding conventions, and the process to propose changes.

If you are new to the project, also see:
- Developer documentation: https://developer.blender.org/docs/
- Developer forum: https://devtalk.blender.org
- Issue tracker and code review: https://projects.blender.org

Note: The authoritative, in-depth documentation lives on the developer site. This file provides a concise, repo-local guide.

## Code of Conduct

Be respectful and welcoming. Act professionally and help foster a collaborative environment.

## Getting started

1) Fork the repository and clone it with submodules and Git LFS data:

```
git clone https://projects.blender.org/blender/blender.git
cd blender
make update  # or `make.bat update` on Windows
```

2) Build a developer-friendly configuration:

```
# Linux/macOS
make ninja developer

# Windows
make.bat ninja developer
```

3) Run tests locally when relevant:

```
make test
```

See README.md for detailed build and run instructions.

## Branching and workflow

- Base your work on a fresh branch created from the latest `main`.
- Keep changes focused and as small as practical.
- Rebase your branch on top of `main` to keep history clean.
- Open a change (pull request/patch) early as a Draft to get feedback.

### Commit messages

- Use concise subject lines (50–72 chars), imperative mood.
- Add a blank line followed by a more detailed explanation when needed.
- Reference issues or tasks when applicable (e.g. `Fix #12345`).
- Group logical changes into separate commits.

Examples:

```
CMake: enable unity build by default except for 3.28.2
BLI: fix integer overflow in hash combine
Cycles: add optional HIP-RT support toggle
```

## Coding style

Follow the project’s established styles. Key references:
- C/C++: clang-format preset in .clang-format, conventions in developer docs.
- CMake: see tools/check_source/check_cmake_consistency.py and existing files.
- Python: PEP 8 with project-specific settings; run `make format` to auto-format.

Run style and consistency checks locally when possible:

```
# Format a subset of paths
make format PATHS="source/blender/blenlib source/blender/blenkernel"

# Static checkers and spell-checkers
make check_cppcheck
make check_cmake
make check_spelling_c
make check_spelling_py
```

## Testing

- Prefer adding or updating tests alongside code changes.
- Use `ctest` via the `make test` target.
- For Python API docs generation or checks, see `make doc_py`.

## Submitting changes

- Submit your patch/PR to https://projects.blender.org with a clear description, rationale, and testing notes.
- Expect code review; address feedback promptly.
- CI may run platform builds; keep changes portable.

## Large files and submodules

- This repository uses Git LFS for some assets. Run `make update` to fetch required LFS files.
- Some third-party dependencies are managed in `lib/` and via `build_files/`. Do not vendor new third-party code without prior discussion.

## Security

- Report security issues responsibly. Contact the Blender Foundation or maintainers through private channels listed on the website.

## License

By contributing, you agree that your contributions will be licensed under the project’s license (GPL-3.0-or-later unless otherwise noted). Individual files may carry different but compatible licenses.
