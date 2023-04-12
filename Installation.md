
## Installation (Linux)
Required packages:
```console
sudo apt-get install python3-dev gcc g++ cmake libboost-test-dev
```
Required Python modules:
```console
sudo pip3 install numpy scipy
```
Installation ([configure.sh](https://github.com/manuelmessmer/TIBRA/tree/main/configure.sh)):
```console
sh configure.sh
```
To run TIBRA make sure LD_LIBRARY_PATH and PYTHONPATH are pointing to your TIBRA folder:
```console
export PYTHONPATH=/path/to/TIBRA/
```
```console
export LD_LIBRARY_PATH=/path/to/TIBRA/libs/
```
## Installation (Windows)
Use branch: [windows_installation](https://github.com/manuelmessmer/TIBRA/tree/windows_installation). Will be available in main branch soon.

Required packages:
* [Download Visual Studio](https://visualstudio.microsoft.com/de/vs/community/) <br> Install the Desktop development with C++ workload with the Visual Studio Installer to acquire all necessary depencencies to compile C++ projects.
* [Download CMake](https://cmake.org/) <br> Once installing, please do not forget to mark the option: **Add CMake to the system PATH for all users**
* [Download Python](https://www.python.org/downloads/) <br> You will need at least Python 3.8 (recommended 3.8/3.9/3.10). **Do not use 3.11**.
* [Download Boost](https://www.boost.org/users/download/) <br> Extract the zip folder on your machine. 

Build unit_test_framework from the Boost library:
```consloe
cd \path\to\boost\
```
Execute
```console
 bootstrap.bat
```
and
```console
 b2 address-model=64 architecture=x86 --with-test link=shared --prefix=boost_install install
```
Required Python modules:
```console
pip install numpy scipy
```
Installation ([configure.bat](https://github.com/manuelmessmer/TIBRA/tree/main/configure.bat)):
```console
configure.bat
```        

Set Paths:
```
set PYTHONPATH=%PYTHONPATH%;C:/path/to/TIBRA
set PATH=%PATH%;C:/path/to/TIBRA/libs
```
If you want to run the CPP tests, you also need to set the PATH to the compiled unit_test_framework:
```
set PYTHONPATH=%PYTHONPATH%;C:/path/boost_1_81_0/boost_install/lib
```