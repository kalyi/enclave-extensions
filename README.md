# Enclave extensions

A collection of opt-in features for [Eclipse Enclave](https://enclave.eclipse.dev/).

## Install

Install the feature you need from Git on the host. For example, to install TeX Live:

```sh
enclave features add kalyi/enclave-extensions --name texlive
```

Use `--name cpp-cmake-boost` for the C++ feature, or `--all` instead of `--name` to install all features. To install from a local checkout, replace `kalyi/enclave-extensions` with `.` and run the command from this repository. The installer reads committed files.

Then enable the installed feature from the checkout of the project you want to work on:

```sh
enclave --features +texlive
```

Use `+cpp-cmake-boost` for the C++ feature. To refresh features installed from GitHub, run `enclave features update kalyi/enclave-extensions` on the host.

## Features

| Feature | Adds to the Enclave image |
| --- | --- |
| [cpp-cmake-boost](features/cpp-cmake-boost/) | Clang, CMake, CTest, and the Boost C++ headers |
| [texlive](features/texlive/) | TeX Live, bibliography and build tools, LaTeX linting and diffs, and PDF utilities |
