# Use the tool

There are few steps needed:
1. Set up a virtualenv.
2. Download tool
3. Setup dependencies
4. Install and run the tool.

Let's go over these steps in more details.

(more details to come soon, now very rough instructions)

## Virtualenv

See more detailed instructions [here](/log2timeline/PlasoScaffolder/wiki/Running-scaffolder-in-virtualenv).
```
$ virtualenv -p PATH_TO_PYTHON3_BINARY NAME
```

eg:
 
```
$ virtualenv -p /usr/bin/python3 scaffolderenv
$ source scaffolderenv/bin/activate
```

## Project

Once you've activated the virtualenv, fetch the source.

```
$ git clone https://github.com/log2timeline/PlasoScaffolder.git
```

And now you are ready to install dependencies and the tool itself.

## Dependencies

The tool depends on few dependencies, all of which are listed in the `requirements.txt` file, use pip to install all the dependencies (it is not recommended to run pip outside of your virtualenv since it will ignore your operating system package manager).

```
$ cd PlasoScaffolder
$ pip3 install --upgrade pip
$ pip3 install -r requirements.txt
```

## Install and run the tool.

Now it is time to install the tool itself.

```
$ python3 setup.py build && python3 setup.py install
```

And finally to run it, to generate files (n.b. you'll need to first fetch the source of whatever project you are adding code to, eg. plaso).

The first step is to have a working git repo for the project you are about to generate code for, eg. plaso. You'll need to have your own fork of the project, clone your fork and then work from that one. Here is an example of fetching and syncing your personal fork:

```
$ git clone https://github.com/kiddinn/plaso.git
$ cd plaso
$ git remote add upstream https://github.com/log2timeline/plaso.git
$ git pull --rebase upstream master
```

Once this is ready you can start using the l2t_scaffolder tool.

```
$ l2t_scaffolder.py 
   == Starting the scaffolder ==
Gathering all required information.

Available definitions: 
  [1] plaso
  [2] timesketch
Definition choice: 1
plaso chosen.

Path to the project root: plaso
Path [plaso] set as the project path.

Name of the module to be generated. This can be something like "foobar sqlite" or "event analytics".

This will be used for class name generation and file name prefixes.
Module Name: 
...
```

After that it is a simple manner of following the instructions given by the tool.