# C++ with CMake and Boost

Adds `cmake` (including `ctest`) and `libboost-dev` to the standard Debian-based Enclave image. The image already provides GCC and Make. This feature supplies Boost headers, not additional compiled Boost libraries; projects that link to those libraries may need extra packages.

Enable it with `enclave --features +cpp-cmake-boost` from your project checkout after [installing the feature](../../README.md). To check the tools inside Enclave, run `c++ --version`, `cmake --version`, and `ctest --version`.

APT fetches the packages when Enclave builds the image. The feature adds no runtime network access, credentials, ports, persistent caches, or startup scripts. It does not set compiler or architecture flags, and package versions follow the base image's APT repositories.
