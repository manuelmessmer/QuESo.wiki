# Testing

QuESo uses Boost.Test for C++ tests and pytest for Python tests.

## Test Layout

```text
queso/tests/
├── cpp/       C++ test sources and helpers
├── python/    pytest modules and shared fixtures
└── data/      meshes, settings, and expected results
```

Test data is shared by C++ and Python tests where the scenario is the same.
Published examples remain self-contained under `examples/`.

## Build Tests

### Linux

```console
sudo apt-get install libboost-test-dev
python3 -m pip install pytest numpy scipy

cmake --preset linux -DQUESO_BUILD_TESTING=ON
cmake --build --preset linux --target _core test_queso test_queso_thingi10k
```

### Windows

```console
python -m pip install pytest numpy scipy

cmake --preset win -DQUESO_BUILD_TESTING=ON -DBoost_ROOT="C:\path\to\vcpkg\installed\x64-windows"
cmake --build --preset win --target _core test_queso test_queso_thingi10k
```

## Run the Default Suites

Generated runners configure `PYTHONPATH` and the C++ test-data path.

Linux:

```console
./out/build/linux/bin/run_tests cpp
./out/build/linux/bin/run_tests py
```

Windows:

```console
out\build\win\bin\run_tests.cmd cpp
out\build\win\bin\run_tests.cmd py
```

The Python runner excludes tests marked `kratos`.

## Run pytest Directly

```console
export PYTHONPATH=$PWD/out/build/linux:$PYTHONPATH
python3 -m pytest queso/tests/python
```

The test `conftest.py` applies `not kratos` when no marker expression is given.

Useful selections:

```console
# Kratos-dependent tests, including coupled examples
python3 -m pytest queso/tests/python -m kratos

# Published example smoke tests
python3 -m pytest queso/tests/python -m examples

# One module
python3 -m pytest queso/tests/python/test_settings.py

# One test
python3 -m pytest queso/tests/python/test_settings.py::test_defaults_and_json_io_component_conversion
```

| Marker | Meaning |
| --- | --- |
| `kratos` | Requires a compatible Kratos installation. |
| `examples` | Runs a published example from `examples/`. |

> [!NOTE]
> Kratos example tests carry both `examples` and `kratos` markers.

## Run C++ Tests Directly

```console
./out/build/linux/queso/tests/bin/test_queso -- queso/tests/data
```

Run one Boost suite or case:

```console
./out/build/linux/queso/tests/bin/test_queso \
  --run_test=SettingsTestSuite/* -- queso/tests/data
```

## Kratos Tests

Set `PYTHONPATH` to both QuESo and Kratos, initialize any required solver
environment, then select the marker:

```console
export PYTHONPATH=$PWD/out/build/linux:/path/to/Kratos/bin/Release:$PYTHONPATH
python3 -m pytest queso/tests/python -m kratos
```

> [!WARNING]
> Coupling tests require the Kratos build from
> [manuelmessmer/Kratos](https://github.com/manuelmessmer/Kratos) until
> `KratosMultiphysics.CouplingGeometry` is available in Kratos master.

## ThingI10K

The ThingI10K suite runs robustness checks over nearly 5,000 models from the
[Thingi10K database](https://ten-thousand-models.appspot.com/). Download the
corpus first, then pass the directory prefix containing `<model-id>.stl` files:

```console
./out/build/linux/bin/run_tests thingi10k /path/to/thingi10k/STLs/
```

The trailing separator is required because the runner appends the model ID and
`.stl` to the prefix.

### Related

- [Installation](Installation)
- [Kratos Interface](Kratos-Interface)
