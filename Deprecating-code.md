## Deprecating code  

The overview of steps required to deprecate code (i.e. a function or a method)
include:
1. Create a replacement function/method  
2. Mark the old function/method as deprecated  
3. Redirect old function/method to the new implementation  
4. Update the internal usage across the codebase  
5. Update unit tests  
6. Update documentation  

[Deprecating the cogent3.util.table.tolist()](https://github.com/cogent3/cogent3/pull/1597)
function will be used as an example for how to deprecate cogent3 code. In this
example, the `tolist()` function will be deprecated in place of `to_list()` to
conform to PEP8 standards.  

### 1. Creating a replacement function/method  

Begin the deprecation process by adding a new function or method that will
replace the old one. Copy the contents of `tolist()` into a new method
`to_list()`:  
```python
def tolist(args):
	...
	return result

def to_list(args):
	...
	return result
```

In some cases, you many need to add the function to a new location.  

### 2. Marking the old function/method as deprecated  

Use the decorator `c3warn.deprecated_callable()` 
```python
from cogent3.util import warning as c3warn

@c3warn.deprecated_callable(version="2024.1", reason="PEP8", new="to_list")
def tolist(args)
```

---

### If deprecating an argument

- Add new argument name to function signature
- Trigger the deprecation warning when that argument is used
- Refactor the function / method internals to using the new name
- Modify the tests to using the new name

### If deprecating a function / method

- Copy code to new location
- Modify the tests to using the new name and make sure they all pass
- In the old function / method
    - Leave it in place
    - Add the "skip coverage" markup to the definition line
    - Insert the `deprecated()` call in old function / method
    - Replace internals with a call to the new location

Then you are done with code changes, proceed to the docs!

## Check the documentation

Having made your changes to code, check that you have updated all uses in the documentation (stored under `doc/`). If there's any ambiguity in what you need to do, please post a question as a comment on the Issue.

## Final tests!

Once you've made all edits, use `nox` to run the standard test suite

```
$ nox -s test-<python version>
```

and test the code in the docs

```
$ nox -s testdocs-<python version>
```

## Finish it!

Commit the changes, push to your GitHub clone. From GitHub, make the pull request.

We thank you!!
## Discontinuing code

---

### Change a function / method signature

Inside the function / method, do the following local import.

```python
from cogent3.util.warning import deprecated
```

This function has the following signature:

- _type: should be one of class, method, function, argument
- old: the old name
- new: the new name
- version: the version by which support for the old name will be discontinued

### To remove code completely without replacement

Inside the function / method, do the following local import.

```python
from cogent3.util.warning import discontinued
```

Arguments are the same as above, but there is no new name.

#### Annotate the function / method to skip coverage checks

If the code is to be completely removed, add the following markup to tell coverage to exclude it from measurement.

```python
def being_discontinued():   # pragma: no cover
    pass
```

### If discontinued

Leave the existing tests in place.

Change all `cogent3` uses of the code to the replacement. For example, if we are discontinuing a `std()` function in favour of using `numpy.std()`, we replace all calls to our `std()` with calls to `numpy.std()`.

