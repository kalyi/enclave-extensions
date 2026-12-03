# cpp-cmake-boost

Clang, CMake, and Boost headers for C++ development. Opt-in (disabled by default).

**Priority**: 100 (Enclave default)

```sh
enclave features add kalyi/enclave-extensions --name cpp-cmake-boost
enclave --features +cpp-cmake-boost  # from your project checkout
```

## Packages (APT)

| Package | Purpose |
| --- | --- |
| `clang` | C and C++ compilers (`clang`, `clang++`) |
| `cmake` | Build configuration and CTest |
| `libboost-dev` | Boost C++ headers |

## Usage

GCC and Make remain available, and the feature does not change the default compiler. To check the tools inside Enclave, run `clang++ --version`, `cmake --version`, and `ctest --version`.

To try Clang for a C++ project, configure CMake in a separate build directory so it doesn't reuse a GCC cache:

```sh
cmake -S . -B build/clang-debug -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=Debug
cmake --build build/clang-debug
```

## Credentials, egress, and persistence

No credentials, extra runtime network access, ports, persistent caches, or startup scripts. APT fetches the packages when Enclave builds the image.

## Limitations

The feature does not set compiler or architecture flags. Projects that link to compiled Boost libraries may need extra packages. Package versions follow the base image's APT repositories.
