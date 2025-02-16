
## Installation (Linux)
Install required packages.
```console
sudo apt-get install python3-dev gcc g++ cmake 
```
The following dependency is only required for the cpp test suite ([QUESO_BUILD_TESTING=ON](https://github.com/manuelmessmer/QuESo/tree/main/configure.sh)). If cpp tests are not built, `libboost-test-dev` is not needed.
```console
sudo apt-get install libboost-test-dev
```

Install required Python modules.
```console
sudo pip3 install numpy scipy
```
Install QuESo :cheese: ([configure.sh](https://github.com/manuelmessmer/QuESo/tree/main/configure.sh)).
```console
sh configure.sh
```
To run QuESo make sure LD_LIBRARY_PATH and PYTHONPATH are pointing to your QuESo folders.
```console
export PYTHONPATH=/path/to/QuESo/
```
```console
export LD_LIBRARY_PATH=/path/to/QuESo/libs/
```
## Installation (Windows)
Install required packages.
* [Download Visual Studio](https://visualstudio.microsoft.com/de/vs/community/) <br> Install Desktop development with C++ workload using the Visual Studio Installer to acquire all the dependencies required to compile C++ projects.
* [Download CMake](https://cmake.org/) <br> Please check this option during installation: **Add CMake to the system PATH for all users**.
* [Download Python](https://www.python.org/downloads/) <br> You will need at least Python 3.8 (recommended 3.8/3.9/3.10). **Do not use 3.11**.
* [Download Boost](https://www.boost.org/users/download/) (Boost is only required for the cpp test suite ([QUESO_BUILD_TESTING=ON](https://github.com/manuelmessmer/QuESo/tree/main/configure.sh)). If cpp tests are not built, Boost is not needed.) <br> Extract the zip folder on your machine. 

   Build the `unit_test_framework` from the Boost library.
   ```console
   cd \path\to\boost\
   ```

   ```console
   bootstrap.bat
   b2 address-model=64 architecture=x86 --with-test link=shared --prefix=boost_install install
   ```
Install required Python modules.
```console
pip install numpy scipy
```
Install QuESo :cheese: ([configure.bat](https://github.com/manuelmessmer/QuESo/tree/main/configure.bat)).
```console
configure.bat
```        

Set paths.
```
set PYTHONPATH=%PYTHONPATH%;C:/path/to/QuESo
set PATH=%PATH%;C:/path/to/QuESo/libs
```
If you want to run the the cpp tests, you also need to set the PATH to the compiled `unit_test_framework`.
```
set PATH=%PATH%;C:/path/boost_1_81_0/boost_install/lib
```