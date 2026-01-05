QuESo has a C++ and a Python unit test suite.
You can run the corresponding tests with the following shell scripts.

Linux:
```console
./path/to/out/build/linux/bin/run_tests [option]
```
Windows:
```console
path/to/out/build/win/bin/run_tests.cmd [option]
```
with: `set PATH=%PATH%;path/to/vcpkg/installed/x64-windows/bin`

Available [options]: `py` or `cpp`.

There is also a large test using nearly 5000 STLs from the [Thingi10K database](https://ten-thousand-models.appspot.com/). To run the test, you must first download the corresponding files. 

Linux:
```console
./path/to/out/build/linux/bin/run_tests thingi10k /path/to/downloaded/thingi10k/STLs
```

Windows:
```console
path/to/out/build/win/bin/run_tests.cmd thingi10k /path/to/downloaded/thingi10k/STLs
```