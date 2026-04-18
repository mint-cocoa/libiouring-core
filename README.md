# libiouring-core

`libiouring-core` is the standalone extraction of the `ServerCore` runtime from
the original monorepo.

## Scope

- io_uring wrapper and event model
- listener and session lifecycle
- pooled send/recv buffers
- send queue and backpressure primitives
- job queue and timer utilities

## Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

## Requirements

- Linux with `io_uring` support
- CMake 3.16+
- GCC 13+ or Clang 17+
- `liburing-dev`

## Tests

```bash
cmake -S . -B build-tests -DCMAKE_BUILD_TYPE=Release
cmake --build build-tests -j$(nproc)
ctest --test-dir build-tests
```

## Repository layout

- `include/servercore`
  - public runtime headers
- `src/io`
  - listener/session implementation
- `src/ring`
  - io_uring implementation
- `src/job`
  - queue and timer implementation
- `tests`
  - core runtime tests
