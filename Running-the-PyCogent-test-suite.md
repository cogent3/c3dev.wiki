## From within the project root

Just run the tests using python 3.7

```
$ cd <to Cogent3>
$ tox -e py37
```

OR, directly using `pytest`

```
$ cd <to Cogent3>/tests
$ pytest
```

## Running a single test module

Because of dependencies on the `tests/data` directory, you can only run individual unittests from within `tests`. For example,

```
$ cd <to PyCogent3/tests>
$ pytest test_util
```

## Running a single test method

Testing one method in a file

```
$ pytest -k test_union_value_dict
```