## Overview

TODO: Brief information on what a docstring (example) is, `.rst` format.

An overview for writing and testing docstring examples is as follows:
1. Select a method/function to document  
2. Parameters - Check the parameter definitions are clearly written and include type hints  
3. Examples - include example usage of the method/function
4. Test the docstring examples with doctest
5. Build the documentation  
6. Submit PR  

## Parameters

Ensure all the function/method arguments are included and have descriptions of what they do, and the possible options if required. Descriptions should be informative for users. 

For methods, `self` does not need to be included.

Ensure all parameters are type hinted. 

Parameter descriptions should be indented, new < 80 columns.

## Examples

### Descriptions
Provide a brief description of what the method/function does. Include any relevant background information to help with understanding the usage of the method/function. 

For example, in `cogent3.app.sample`, the `omit_degenerates()` docstring contains information on degenerate characters.


### How-to develop examples
Identify working examples to include in the docstring. These should cover the intended usage of the method/function and cover various inputs that can be used. Aim to include examples that cover each parameter.

A good source for examples is to check the unit tests for a method/function. Tests can be found in `Cogent3/tests/` under the matching module name.

Develop examples and check they work interactively (i.e. in a Jupyter notebook). This is useful for identifying the expected output (more details below).

Each example should have:
- a brief (1-2 sentence) description on what it does
- the code to run it
- the expected output of the code

Lines where code should be executed should begin with `>>> `. The expected output should follow directly after the last line of executed code. For example:

```python
>>> x = "Example text"
>>> print(x)
"Example text"
```

Refer to the [NumPy docstring standards](https://numpydoc.readthedocs.io/en/latest/format.html#examples) for more examples and formatting.

TODO: Did I lint the docstrings??

### How-to test docstring examples  

In your terminal, navigate to the folder where the module of the documented method/function is.

To test your examples, run:
```bash
$ pytest --doctest-modules -k function_name
```

If successful, you should see a completed progress bar, without any `FAILED: ...` messages.

### How-to build documentation

Once all tests have passed, build the documentation with Sphinx:
```bash
$ cd Cogent3/doc
$ make html
```

Check that the changes look ok by opening `_build/html/index.html` and navigating to the edited page!

## Next steps

Once the examples are working, and the documentation is built and looks good, you are ready to add your contribution to the Cogent3 GitHub. Refer to [[The development workflow]] for instructions on committing your changes and submitting a pull request. 



> [!IMPORTANT]
> Ensure that your [feature branch is up-to-date](https://github.com/cogent3/c3dev/wiki/Development-practices-for-cogent3#keeping-your-feature-branch-updated) with the `cogent3/develop` branch before submitting a PR.