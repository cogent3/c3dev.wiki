This guide will show you how to prepare your local environment for cogent3
development, including how to retrieve a local copy of the cogent3 codebase and
installing the neccessary tools and dependencies.  

## How to get a local copy of the code  

We recommend
[setting up ssh keys access on GitHub](https://devconnected.com/how-to-setup-ssh-keys-on-github/)
for the project and uploading it. It makes communicating with the repo much
easier!  

On GitHub, fork the [`cogent3`](https://github.com/cogent3/cogent3) repository.  

Then, get local copies of the forked `cogent3` repo and the original `c3dev`
repo by cloning (via ssh):  

```bash
git clone git@github.com:<YOUR_GITHUB_USERNAME>/cogent3.git cogent3
git clone git@github.com:cogent3/c3dev.git c3dev
```  

To be able to sync your local changes with the original repository, specify
a new remote `upstream` repository:  

```bash
cd cogent3/
git remote add upstream https://github.com/cogent3/cogent3.git
```  

Verify the new `upstream` repository was added successfully with `git remote -v
`:  

```bash
origin    git@github.com:<YOUR_GITHUB_USERNAME>/cogent3.git (fetch)
origin    git@github.com:<YOUR_GITHUB_USERNAME>/cogent3.git (push)
upstream  https://github.com/cogent3/cogent3.git (fetch)
upstream  https://github.com/cogent3/cogent3.git (push)
```  

## How to install a python version and development tools  

_TODO:_ Instructions how to make a "blank" conda env for the correct python
version.  

Install cogent3 in "develop mode" with all the necessary dependencies:  
```bash
pip install -e .
flit install --deps all -s --python `which python`
```

## Testing the cogent3 development installation  

To verify that `cogent3` has been installed correctly, run the test-suite for
the python version specified in your conda install:  
```bash
$ nox -s test-<PYTHON_VERSION> # e.g. 3.10
> nox > * test-<PYTHON_VERSION>: success
```  

## docker  

_TODO_

You are now ready to [[contribute code|How to Contribute]]! 
