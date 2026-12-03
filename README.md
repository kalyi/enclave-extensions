# Enclave extensions

A collection of opt-in features for [Eclipse Enclave](https://enclave.eclipse.dev/).

| Feature | Adds to the Enclave image |
| --- | --- |
| [cpp-cmake-boost](features/cpp-cmake-boost/) | Clang, CMake, CTest, and the Boost C++ headers |

Install from Git on the host:

```sh
enclave features add <extension-repo-url>
```

To install from a local checkout instead, run `enclave features add .` from this repository after committing any changes you want to install. If the repository contains multiple features, add `--name cpp-cmake-boost` to select this one explicitly.

From the checkout of the project you want to work on, start Enclave with:

```sh
enclave --features +cpp-cmake-boost
```

To refresh an installed copy from its Git source, run `enclave features update cpp-cmake-boost` on the host.
