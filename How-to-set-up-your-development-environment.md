This guide will show you how to prepare your local environment for cogent3
development, including how to retrieve a local copy of the cogent3 codebase and
installing the neccessary tools and dependencies. Before beginning, you will
need to have installed
[git](https://git-scm.com/downloads), 
[conda](https://docs.conda.io/projects/miniconda/en/latest/), and
[pip](https://pip.pypa.io/en/stable/installation/).  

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

Create a new conda environment with a specifc python version to develop with.
Here, `3.11` will be used as an example:  
```bash
conda create -n c3dev-3.11 python=3.11
conda activate c3dev-3.11
```  

Install cogent3 in "develop mode" with all the necessary dependencies:  
```bash
pip install -e .
pip install flit
flit install --deps all -s --python `which python`
```

## Testing the cogent3 development installation  

To verify that `cogent3` has been installed correctly, run the test-suite for
the python version specified in your conda install with:  
```bash
nox -s test-3.11
```  

Unit tests will be run for each module, and if succesful, the final line of the
output should look like:  
```
nox > Session test-3.11 was successful
```  

## docker  

_TODO_

---


