## From within the project root

```
$ cd <to PyCogent3>
$ ./run_tests
```

You can make the tests allow standard out using 

```
$ ./run_tests --output-ok
```

You can see which tests are being run

```
$ ./run_tests --verbose
```

## From within the tests directory

```
$ python alltests.py
```

This is **not** exactly the same as `run_tests`, since the latter ensures you are testing against the library version in the same directory as itself. the `alltests` approach uses an *installed* PyCogent3.

## Running a single test module

Because of dependencies on the `tests/data` directory, you can only run individual unittests from within `tests`. For example,

```
$ cd <to PyCogent3/tests>
$ python test_core/test_alignment.py
```