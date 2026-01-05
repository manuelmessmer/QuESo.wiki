
## Installation (Linux)
### Install required dependencies
```console
sudo apt-get install python3-dev gcc g++ cmake 
```
### Install optional dependencies
The following dependency is only required for the cpp test suite: `-DQUESO_BUILD_TESTING=ON`. If cpp tests are not built, `libboost-test-dev` is not needed. Default: `-DQUESO_BUILD_TESTING=OFF`.
```console
sudo apt-get install libboost-test-dev
```

### Install required Python modules
```console
pip install numpy scipy
```
### Install QuESo :cheese: 
```console
cmake --preset linux 
cmake --build --preset linux --target install
```
To run QuESo, make sure the `PYTHONPATH` is pointing to your build or installation folder, which will contain the QuESoPythonModule, e.g.,
```console
export PYTHONPATH=/path/to/out/build_or_install/linux
```
## Installation (Windows)
### Install required dependencies
* [Download Visual Studio](https://visualstudio.microsoft.com/de/vs/community/) <br> Install Desktop development with C++ workload using the Visual Studio Installer to acquire all the dependencies required to compile C++ projects.
* [Download CMake](https://cmake.org/) 
* [Download Python](https://www.python.org/downloads/) 
### Install optional dependencies 
* Install Boost Test (Boost Test is only required for the cpp test suite: `-DQUESO_BUILD_TESTING=ON`. If cpp tests are not built, Boost Test is not needed.) 

   Installation via VCPKG.
   ```console
   git clone https://github.com/Microsoft/vcpkg.git
   cd vcpkg
   .\bootstrap-vcpkg.bat
   .\vcpkg install boost-test:x64-windows
   ```
   For CMake to find the installed package, set
   ```console
   -DBoost_ROOT=path/to/vcpkg/installed/x64-windows
   ```
### Install required Python modules
```console
pip install numpy scipy
```
### Install QuESo :cheese:
```console
cmake --preset win
cmake --build --preset win --target install
```
or       
```console
cmake --preset win -DQUESO_BUILD_TESTING=ON -DBoost_ROOT="path/to/vcpkg/installed/x64-windows"
cmake --build --preset win --target install
```

To run QuESo, make sure the `PYTHONPATH` is pointing to your build or installation folder, which will contain the QuESoPythonModule, e.g.,
```
set PYTHONPATH=%PYTHONPATH%;C:/path/to/out/build_or_install/
```
If you want to run the cpp tests, you also need to set the `PATH` to the compiled `unit_test_framework`.
```
set PATH=%PATH%;C:/path/vcpkg/installed/x64-windows/bin
```