# Project Overview

[[Code of Conduct]]

# OUT-OF-DATE

Much of what follows is the content migrated from bitbucket, where we were using mercurial for version control.

We will update these instructions for our new home on GitHub soon!

# Useful references

[[Coding Style]]

[[Configuring Mercurial]]

[[Useful mercurial commands]]

[[Installing PyCogent3 for development]]

[[Running the PyCogent test suite]]

[[Writing documentation]]

[[Cautionary notes for development]]

[[Connecting to Azure]]

# Sample data

The directory `tests/data` contains a number of sample files that are useful for demonstration purposes.

```python
>>> from cogent3 import LoadSeqs, LoadTree
>>> aln = LoadSeqs('<path/to/PyCogent3Apps>/tests/data/brca1.fasta', moltype='dna')
>>> tree = LoadTree('<path/to/PyCogent3Apps>/tests/data/murphy.tree')
```

# Style for docstrings

See [the numpy guidelines](https://numpydoc.readthedocs.io/en/latest/format.html)

# Style for mercurial commit messages

Commit message formatting follows that of [numpy](http://docs.scipy.org/doc/numpy/dev/gitwash/development_workflow.html). Replicated below for convenience.

| Commit Prefix |                                                 For |
|---------------|-----------------------------------------------------|
|          API: |                        an (incompatible) API change |
|        BENCH: |                      changes to the benchmark suite |
|          BLD: |                    change related to making a build |
|          BUG: |                                             bug fix |
|          DEP: |  deprecate something, or remove a deprecated object |
|          DEV: |                         development tool or utility |
|          DOC: |                                       documentation |
|          ENH: |                                         enhancement |
|        MAINT: |       maintenance commit (refactoring, typos, etc.) |
|          REV: |                            revert an earlier commit |
|          STY: |                        style fix (whitespace, PEP8) |
|          TST: |                   addition or modification of tests |
|          REL: |                          related to a release       |