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
$ virtualenv NAME
```

eg:
 
```
$ virtualenv scaffolderenv
$ source scaffolderenv/bin/activate
```

## Project

```
$ git clone https://github.com/log2timeline/PlasoScaffolder.git
```

## Dependencies

```
$ cd PlasoScaffolder
$ pip3 install -r requirements.txt
```

## Install and run the tool.

```
$ python3 setup.py build && python3 setup.py install
```
