Changing the API in a project that has public users require we don't just change it, but include a notice of the intended change and what the alternate is (if any). Follow these steps.

## To change a signature

Inside the function / method, do the following local import.

```python
from cogent3.util.warning import deprecated
```

This function has the following signature:

- _type: should be one of class, method, function, argument
- old: the old name
- new: the new name
- version: the version by which support for the old name will be discontinued

## To remove code completely without replacement

Inside the function / method, do the following local import.

```python
from cogent3.util.warning import discontinued
```

Arguments are the same as above, but there is no new name.

### Annotate the function / method to skip coverage checks

If the code is to be completely removed, add the following markup to tell coverage to exclude it from measurement.

```python
def being_discontinued():   # pragma: no cover
    pass
```

## If discontinued

Leave the existing tests in place.

Change all `cogent3` uses of the code to the replacement. For example, if we are discontinuing a `std()` function in favour of using `numpy.std()`, we replace all calls to our `std()` with calls to `numpy.std()`.

Then you are done! Commit the changes and make the pull request.

## If deprecating an argument

- Add new argument name to function signature
- Trigger the deprecation warning when that argument is used
- Refactor the function / method internals to using the new name
- Modify the tests to using the new name

Then you are done! Commit the changes and make the pull request.

## If deprecating a function / method

- Copy code to new location
- Modify the tests to using the new name and make sure they all pass
- In the old function / method
    - Leave it in place
    - Add the "skip coverage" markup to the definition line
    - Insert the `deprecated()` call in old function / method
    - Replace internals with a call to the new location

Then you are done! Commit the changes and make the pull request.

## Special case of deprecating `cogent3.util.unit_test`

Prior to 2007, the sophistication of testing frameworks for numerical calculations was limited. So we wrote our own. This is no longer the situation, so we need to replace usage of our own framework. The major issues we need to deal with are numerical precision and the special case of comparing numpy arrays.

We can handle comparisons involving numpy using the functions available under `numpy.testing`. For instance, `assert_allclose()`.

To start the conversion change lines like
```python
from cogent3.util.unit_test import TestCase, main
```
to
```python
from unittest import TestCase, main
```
run the tests for the specific file and work on each failing method at a time.

### `unit_test.TestCase` method replacements

- assertContains(container, element) replace with assertIn(element, container).
- assertNotContains(container, element) with assertNotIn(element, container)
- assertEqualItems() with assertCountEqual()
- assertEqual() with numpy.testing.assert_equal()
- self.assertLessThan() with self.assertLess()