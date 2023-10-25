This how-to guide will go through the contribution process, covering how to
select an issue to tackle, through to submitting your contributions for review.

You should have already
[[set up your development environment|How to set up your development
environment]].  

## Select an issue to work on  

For a first time contributor, we recommend you select an issue labelled as a
[good first issue](https://github.com/cogent3/cogent3/contribute).

Once you've picked the issue, **comment on it letting us know you'd like to
tackle it**. This is let everyone know this issue is being addressed.  

## Create a new feature branch  

To make it easier to track the changes being made, you should work on one issue
per branch.  

On your forked `cogent3` repo create a new `feature` branch and include the
issue number:  
```bash
git checkout -b feature/issue-<ISSUE_NUMBER>
```  

Check that you are on the correct branch with `git branch`:
```bash
  develop
* feature/issue-<ISSUE_NUMBER>
```

## Hack away!  

When working on the issue, refer to the instructions outlined in the original
issue post.  

Importantly, please raise any questions regarding clarity by commenting on the
issue. Don't be afraid to ask for detailed guidance for your first
contribution - we want you to have a good experence so you will keep helping!😁  

Here are some instructions to address specific types of issues:  
- [[Writing documentation]]  
- [[Deprecating code]]  

## Testing the code  

## Writing the commit message  

All commit messages must be succinct and informative. All commit messages must
start with a capitalised acronym according to the numpy style guide.  

<details>
<summary>List of acronyms</summary>
  
| Prefix |                                                 For |
|--------|-----------------------------------------------------|
|   API: |                        an (incompatible) API change |
| BENCH: |                      changes to the benchmark suite |
|   BLD: |                    change related to making a build |
|   BUG: |                                             bug fix |
|   DEP: |  deprecate something, or remove a deprecated object |
|   DEV: |                         development tool or utility |
|   DOC: |                                       documentation |
|   ENH: |                                         enhancement |
| MAINT: |       maintenance commit (refactoring, typos, etc.) |
|   REV: |                            revert an earlier commit |
|   STY: |                        style fix (whitespace, PEP8) |
|   TST: |                   addition or modification of tests |
|   REL: |                                related to a release |
</details>  

For more information and examples, see:
- [Writing NumPy commit messages](https://numpy.org/doc/stable/dev/development_workflow.html#writing-the-commit-message)  

## Code formatting (pre-commit)  

cogent3 uses [black](https://pypi.org/project/black/) for code formatting and
[isort](https://pypi.org/project/isort/) for organising imports.  

These tools should be run after making changes to the code, and before you
are ready to commit.  

```bash
cd cogent3/
black .
isort .
```  

## Syncing  


## Submitting a PR  

- Before doing your pull request, make sure your fork is up-to-date wi
th the parent repo  

When the test suite passes on your machine, push to your fork.  
Make a pull request. This will trigger the test suite on all OSes
 and for the supported versions of Python.  

Your contribution will be reviewed and we may ask for some change
s before accepting it. It's rare for a contribution to be accepte
d without some edits. This is a constructive process and we hope 
you will find our remarks useful.  

Thanks for participating.  

All such fixes are pushed to the `develop` branch, but if you sti
ck with defaults when forking etc.. then this will happen automat
ically.  

Before submitting a pull request, make sure your fork is up-to-date with the
parent repo.  
