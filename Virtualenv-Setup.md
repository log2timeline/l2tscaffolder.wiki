# Setting up scaffolder in virtualenv

For development purposes, l2t_scaffolder can be installed using virtualenv (preferred method).

**Note that this is intended for development use only, and if you aren't comfortable debugging package installation, this is not for you.**

## Fedora Core

### Install virtualenv

To install virtualenv on Fedora Core (or equivalent) run:
```
$ sudo dnf install python3-virtualenv
```

### Installing build dependencies

**TODO add more text**

## Ubuntu

### Installing virtualenv

To install virtualenv on Ubuntu (or equivalent) run:
```
$ sudo apt-get install python-virtualenv python3-virtualenv
```

### Installing build dependencies

**TODO add more text**
```
$ sudo apt-get install libyaml-dev liblzma-dev
```

## Setting up l2t_scaffolder in virtualenv

To create a virtualenv:
```
virtualenv -p PATH_TO_PYTHON3 scaffolderoenv
```
eg:

```
$ virtualenv -p /usr/bin/python3 scaffolderoenv
```


To activate the virtualenv:
```
$ source ./scaffolderenv/bin/activate
```

**Note that using pip outside virtualenv is not recommended since it ignores your systems package manager.**

Install the requirements

```
$ pip3 install --upgrade pip
```

```
$ cd PlasoScaffolder
$ pip3 install -r requirements.txt
```


To deactivate the virtualenv run:
```
$ deactivate
```
