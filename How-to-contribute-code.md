You should have already
[[set up your development environment|How to set up your development environment]].

## Pick an issue

For a first time contributor, we recommend you select an issue labelled as a
[good first issue](https://github.com/cogent3/cogent3/contribute).  

Once you've picked the issue, comment on it letting us know you'd like to
tackle it. This will let everyone know this issue is being addressed.  

## Tackle issue

- Raise any questions regarding clarity on the reported issue, or where to get
sample data.
- Write tests that expose bugs, or, if addressing a bug-report, putting a minimum working example in the corresponding test module.
- If adding a new feature, you should add new tests and these should fully cover your patch.
- New methods / functions should be fully type hinted (where possible) and have docstrings
- Adhere to the [[Coding Style]] guidelines for code and docstrings and run `black` and `isort` before committing.

Note: all tests live under `Cogent3/tests` with test directory structure and test module names largely mirroring those under Cogent3/src/cogent3`.

Don't be afraid to ask for detailed guidance for your first contribution! We want you to have a good experience so you will keep helping 😁!

## Running the test suite  
```bash
nox -s test-<PYTHON-VERSION>
```

## Deprecating code  

If there's an issue indicating some code needs to be deprecated, read the detailed instructions for [[Deprecating Code]].
