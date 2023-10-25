cogent3 utilises `nox` and `pytest` for unit testing. `nox` is used to automate
testing in specific, or multiple, python environments.  

**Note:** `nox` must always be run in the (forked) cogent3 repo.  

To view the different test sessions available, run `nox --list`. The options
should look like:  
```
* test_slow-3.8
* test_slow-3.9
* test_slow-3.10
* test_slow-3.11
* test-3.8
* test-3.9
* test-3.10
* test-3.11
* testmpi-3.8
* testmpi-3.9
* testmpi-3.10
* testmpi-3.11
* testdocs-3.8
* testdocs-3.9
* testdocs-3.10
* testdocs-3.11
```  

The relevant test session should always be run after [[making changes to the
cogent3 code|Contributing code]].  

The pre-push hook.  


## From within the project root

Just run the tests using python 3.10

```
$ cd <to Cogent3>
$ nox -s test-3.10
```

OR, directly using `pytest`

```
$ cd <to Cogent3>/tests
$ pytest
```

## Running a single test module

Because of dependencies on the `tests/data` directory, you can only run individual unittests from within `tests`. For example,

```
$ cd <to Cogent3/tests>
$ pytest test_util
```

## Running a single test method

Testing one method in a file

```
$ pytest -k test_union_value_dict
```
