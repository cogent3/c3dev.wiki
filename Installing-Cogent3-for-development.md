## Why we use conda

If you use the conda approach we describe below, you can take advantage of tools we provide that will automate configuration of a  developer environment. This means, contributing to Cogent3 can be done without interfering any of your other work.

It is possible to contribute without installing miniconda. The major steps that are conda solves are:

- installation of the plotly-orca package for generating image files, used for producing the documentation
- installation of MPI for doing multi-CPU work

These can, of course, be solved by other means.

## Clone the `c3dev` developer repository to your machine

**NOTE:** You should [set up ssh keys access on GitHub](https://devconnected.com/how-to-setup-ssh-keys-on-github/). My advice is you create a new ssh key for this project and upload it. It makes communicating with the repo that much easier!

Having configured your ssh keys, clone the `c3dev` repo from the command line.

```
$ cd ~/repos  # for consistency, this is where I put all my development repositories
$ git clone git@github.com:cogent3/c3dev.git c3dev
```

## Fork Cogent3

On GitHub, fork the [Cogent3](https://github.com/cogent3/cogent3) repository. Then clone (via ssh) that forked repo to a directory called `Cogent3` on your machine (the conda environment file assumes this name).

```
$ cd ~/repos
$ git clone git@github.com:<Your GitHub User Name>/cogent3.git Cogent3
```

## Setup the conda environment

### Install miniconda

[Download the appropriate 64-bit version of miniconda](https://docs.conda.io/en/latest/miniconda.html) and follow the installation instructions for your system.

### Create some shell aliases

Assuming you are on Linux or macOS, edit your `~/.bashrc`/`.zshrc` file, adding the following aliases

```
alias sac='conda activate'
alias sde='conda deactivate'
```
Open a new terminal window for them to take effect.

### Create the conda environment

```
$ cd repos/c3dev
$ conda env create -f c3dev_environment.yml
```

This installs, in developer mode, both `c3dev` and `Cogent3`. (Developer mode means `pip` creates a link to directory containing the repository, rather than doing an actual install. Hence any edits you make to Cogent3 files are environment wide.) Now activate the environment.

```
$ sac c38dev
```

Installed in this environment are several command line tools:

- `cleanup`, removes standard files left over from mercurial operation (do `$ cleanup --help` to see options)

- `jlab_start`, starts the jupyter lab server and opens a browser window

- `revert_c`, if C files have been modified (typically caused by a cython upgrade), reverts the files back to the original and cleans up discards

### Test Cogent3 installed correctly

The following should pass!

```bash
$ tox -e py38
```

### Configuring your repo with pre-commit hooks

I'm assuming you have already setup on username and editor for git. The following command modifies your git config, so back it up before running this!

```bash
$ c3dev_config <path to c3dev root dir> <path to Cogent3 root dir> --skip_jupyter
```

### Configuring jupyter lab

```bash
$ c3dev_config <path to c3dev root dir> <path to Cogent3 root dir> --skip_vc
```

## To run JupyterLab

The `jlab_start` command is installed by `c3dev`. It is a wrapper around `jupyter lab`, redirecting `stderr` and `stdout` to `null`.

```
$ sac c3dev
$ jlab_start  # should open a browser window for you
```

## Deleting the conda environment

**Only if you need to do this!**

```
$ conda env remove -n c38dev
```
