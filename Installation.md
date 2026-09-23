# Installation

QuESo requires CMake 3.21 or newer and a C++20 compiler. The Python package
requires Python 3.9 or newer, NumPy, and SciPy.

## Linux

### Dependencies

```console
sudo apt-get update
sudo apt-get install python3-dev gcc g++ cmake ninja-build
python3 -m pip install numpy scipy
```

Boost.Test is required only when `QUESO_BUILD_TESTING=ON`:

```console
sudo apt-get install libboost-test-dev
python3 -m pip install pytest
```

### Build

```console
git clone https://github.com/manuelmessmer/QuESo.git
cd QuESo
cmake --preset linux
cmake --build --preset linux --target install
```

For a test-enabled build:

```console
cmake --preset linux -DQUESO_BUILD_TESTING=ON
cmake --build --preset linux --target install _core test_queso
```

### Python Path

Import directly from the build tree:

```console
export PYTHONPATH=/path/to/QuESo/out/build/linux:$PYTHONPATH
python3 -c "import pyqueso; print(pyqueso.Model)"
```

Or import from the installation prefix:

```console
export PYTHONPATH=/path/to/QuESo/out/install/linux:$PYTHONPATH
```

## Windows

Install:

- [Visual Studio](https://visualstudio.microsoft.com/vs/community/) with the **Desktop development with C++** workload.
- [CMake](https://cmake.org/download/).
- [Python 3.9 or newer](https://www.python.org/downloads/).
- NumPy and SciPy:

```console
python -m pip install numpy scipy
```

Build QuESo:

```console
cmake --preset win
cmake --build --preset win --target install
```

Set the Python import path:

```console
set PYTHONPATH=C:\path\to\QuESo\out\build\win;%PYTHONPATH%
python -c "import pyqueso; print(pyqueso.Model)"
```

### Windows Test Dependencies

Install Boost.Test with vcpkg:

```console
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg install boost-test:x64-windows
python -m pip install pytest
```

Configure and build tests:

```console
cmake --preset win -DQUESO_BUILD_TESTING=ON -DBoost_ROOT="C:\path\to\vcpkg\installed\x64-windows"
cmake --build --preset win --target install _core test_queso
```

### Related

- [Testing](Testing)
- [Python API](Python-API)
