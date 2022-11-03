## Pick an issue

For a first time contributor, we prefer you pick an issue labelled as a good first issue. [GitHub makes this easy for you to find](https://github.com/cogent3/cogent3/contribute).

Once you've picked the issue, comment on it letting us know you'd like to tackle it. This will let everyone know this issue is being addressed.

## Install Cogent3

This means forking. See the wiki page on [[Installing Cogent3 for development]] for more details.

All such fixes are pushed to the `develop` branch, but if you stick with defaults when forking etc.. then this will happen automatically.

## Tackle issue

- Raise any questions regarding clarity on the reported issue, or where to get sample data.
- Write tests that expose bugs, or, if addressing a bug-report, putting a minimum working example in the corresponding test module.
- If adding a new feature, you should add new tests and these should fully cover your patch.
- New methods / functions should be fully type hinted (where possible) and have docstrings
- Adhere to the [[Coding Style]] guidelines for code and docstrings and run `black` and `isort` before committing.

Note: all tests live under `Cogent3/tests` with test directory structure and test module names largely mirroring those under Cogent3/src/cogent3`.

Don't be afraid to ask for detailed guidance for your first contribution! We want you to have a good experience so you will keep helping 😁!

### Special case – deprecating code

If there's an issue indicating some code needs to be deprecated, read the detailed instructions for [[Deprecating Code]].

## When the test suite passes on your machine...

Make a pull request. This will trigger the test suite on all OSes and for the supported versions of Python.

Your contribution will be reviewed and we may ask for some changes before accepting it. It's rare for a contribution to be accepted without some edits. This is a constructive process and we hope you will find our remarks useful.

Thanks for participating.