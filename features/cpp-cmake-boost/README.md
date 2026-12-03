# C++ with CMake and Boost

Adds `clang` (including `clang++`), `cmake` (including `ctest`), and `libboost-dev` to the standard Debian-based Enclave image. GCC and Make remain available, and the feature does not change the default compiler. Projects that link to compiled Boost libraries may need extra packages.

Enable it with `enclave --features +cpp-cmake-boost` from your project checkout after [installing the feature](../../README.md). To check the tools inside Enclave, run `clang++ --version`, `cmake --version`, and `ctest --version`.

To try Clang for a C++ project, configure CMake in a separate build directory so it doesn't reuse a GCC cache:

```sh
cmake -S . -B build/clang-debug -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_BUILD_TYPE=Debug
cmake --build build/clang-debug
```

APT fetches the packages when Enclave builds the image. The feature adds no runtime network access, credentials, ports, persistent caches, or startup scripts. It does not set compiler or architecture flags, and package versions follow the base image's APT repositories.
