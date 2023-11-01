Changing the API in a project that has public users require we don't just change it, but include a notice of the intended change and what the alternate is (if any).

In the following, I'm assuming you have an account on GitHub and have forked `cogent3`. Find the section below that corresponds to the issue you are addressing and follow these steps. Then read the sections on updating the docs.

## Type Of Change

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