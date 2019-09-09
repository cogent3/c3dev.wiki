## Supported systems

At present, only posix systems are supported (e.g. macos, linux).

## Install miniconda

We are using conda to manage our compute environment and dependencies. [Download the appropriate 64-bit version of miniconda](https://docs.conda.io/en/latest/miniconda.html) and follow the installation instructions for your system.

## Create some shell aliases

Edit your `~/.bashrc` file, adding the following aliases

```
alias sac='conda activate'
alias sde='conda deactivate'
```
Then source it

```
$ source ~/.bashrc
```

or open a new terminal session.

## Clone the `pyco3dev` developer repository to your machine

**NOTE:** You should set up ssh keys access on bitbucket. Do this by clicking on your "Profile and settings > View profile > Settings > Ssh keys". My advice is you create a new ssh key for this project and upload it. It makes communicating with the repo that much easier!

Having configured your ssh keys, clone repos from the command line.

```
$ cd ~/repos  # for consistency, this is where I put all my development repositories
$ hg clone ssh://hg@bitbucket.org/pycogent3/pyco3dev
```

## Fork PyCogent3

On Bitbucket, fork the private `cogent3-apps` repository. Then clone (via ssh) that forked repo to a directory called `PyCogent3Apps` on your machine (the conda environment file assumes this name), in the same directory as the `pyco3dev` repository.

```
$ cd ~/repos
$ hg clone ssh://hg@bitbucket.org/<your private fork> PyCogent3Apps
```

## Setup the conda environment

I've created an initial `conda` environment file and included it in `pyco3dev` repository. Execute that

```
$ cd repos/pyco3dev
$ conda env create -f c3dev_environment.yml
```

This installs, in developer mode, both `pyco3dev` and `PyCogent3`. (Developer mode means `pip` creates a link to directory containing the repository, rather than doing an actual install. Hence any edits you make to PyCogent3 files are environment wide.) Now activate the environment.

```
$ sac c3dev
```

Installed in this environment are several command line tools:

- `cleanup`, removes standard files left over from mercurial operation (do `$ cleanup --help` to see options)
- `jlab_start`, starts the jupyter lab server and opens a browser window
- `revert_c`, if C files have been modified (typically caused by a cython upgrade), reverts the files back to the original and cleans up discards

## Deleting the conda environment

**Only if you need to do this!**

```
$ conda env remove -n c3dev
```

## To run JupyterLab

```
$ sac c3dev
$ jlab_start  # should open a browser window for you
```