QuESo has a C++ and a Python unit test suite.
You can run the corresponding tests with the following driver files.

Linux ([run_tests](https://github.com/manuelmessmer/QuESo/blob/main/run_tests)):
```console
./run_tests [option]
```
Windows ([run_tests.cmd](https://github.com/manuelmessmer/QuESo/blob/main/run_tests.cmd)):
```console
run_tests.cmd [option]
```
Available [options]: `py` or `cpp`.

There is also a large test using nearly 5000 STLs from the [Thingi10K database](https://ten-thousand-models.appspot.com/). To run the test, you must download the corresponding files first. 

Linux ([run_tests](https://github.com/manuelmessmer/QuESo/blob/main/run_tests)):
```console
./run_tests thingi10k /path/to/downloaded/thingi10k/STLs
```

Windows ([run_tests.cmd](https://github.com/manuelmessmer/QuESo/blob/main/run_tests.cmd)):
```console
run_tests.cmd thingi10k /path/to/downloaded/thingi10k/STLs
```