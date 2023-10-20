# Setting up and using your development environment  

_TODO:_ This guide shows you to ...

## Get a local copy of the code  

We recommend
[setting up ssh keys access on GitHub](https://devconnected.com/how-to-setup-ssh-keys-on-github/)
for the project and upload it. It makes communicating with the repo much easier!

On GitHub, fork the [`cogent3`](https://github.com/cogent3/cogent3) repository.
Then, get local copies of the forked `cogent3` repo and the original `c3dev`
repo by cloning (via ssh):  

```bash
git clone git@github.com:<Your GitHub User Name>/cogent3.git cogent3
git clone git@github.com:cogent3/c3dev.git c3dev
```  

## Python version and flit  

_TODO:_ Instructions how to make a "blank" conda env for the correct python
version.  

Flit:  
```bash
cd cogent3/
pip install -e .
flit install --deps all -s --python `which python`
```

## Testing the cogent3 installation  

To test that cogent3 was installed correctly, first install `nox`:  
```bash
pip install --user --upgrade nox
```  

Navigate to the `cogent3` directory and run a test with your version of python3
```bash
$ nox -s test-<python version>
```

## docker  
