# How to create or update packages

**Basic git knowledge is require**

Tips:

> A `stock-linux` folder can contain all of the things reladed to stock-linux.

## What you need

You need to have the following packages installed:
```
git curl make
```

## Installing the tools

Install the [stock-packaging](https://github.com/stock-linux/stock-packaging) tool suite.
```
git clone https://github.com/stock-linux/stock-packaging && cd stock-packaging
sudo make
```
Now you should have `hazel` and `squirrel` in your PATH.

## Fork the packages repo

There is two ways: GUI and CLI.

### GUI

Just fork the [packages](https://github.com/stock-linux/packages) using Github and clone it on your system: 
```
git clone https://github.com/<username>/<repo_name>
```

**Be carefull to always sync your fork**

To do that, go on your github fork and click on "sync". Then `git pull` on your local repo.

### CLI

First you need to have the [packages](https://github.com/stock-linux/packages) on your PC.
```
git clone https://github.com/stock-linux/packages
```
Then create a repo on github, and add it as a remote in your local repo.
```
git remote add fork https://github.com/<username>/<repo_name>`
```
Now, everytime you push, you should do: `git push fork`.

**Be carefull to always sync your fork**

To do that, 
```
git fetch origin
git checkout testing
git rebase origin/testing
```

## Create a package
### Receipe organization

A recipe is ordered like so:
```sh
name=
version=
release=
description=
source=
packager=
makedepends=
# Some functions, for later
```

What is what ?
- `name`: Name of the package
- `version`: Version of the package
- `release`: Revision of the package at the version $version
- `description`: Description of the package
- `source`: Source URL
- `packager`: Packager of the package; your name/pseudo
- `makedepends`: Package needed to build the package

### Receipe functions

You have the following functions that can be created:
- `unpack`: If the source have some issues when unpacking it
- `pre_build`: Before build
- `build` (**needed**): To build the package
  - `build_python`: To build python modules that respect the standards. Already created, just specify it
  - `build_meson`: To build meson packages that respect standards. Already created, just specify it
- `post_build`: To configure some files if needed

### Making the receipe

You need to have the tools and the packages repo on your PC.

And do
```
cd packages  # if you are not inside the repo already

git checkout testing
mkdir <type>/<package_name>
hazel new <type>/<package_name> <version> <source> "<description">
```
If you have an error that said your EDITOR variable is not set, do
```
global EDITOR=<your_prefered_editor>
```
And relunch `hazel`.

Now you should have `<type>/<package_name>/receipe` file opened. You can set the `release` variable to 1 and set the `makedepends` variable if needed like that: `(<dep1> <dep2> ...)`.

### Building the package

To build the package, run
```
hazel <package>
```
and wait..

If you have any error, read the output and the logs located in `~/hazel/logs/<package>-<version>-<release>.log` and if you need help, you can go on our [discord server](https://discord.gg/tBpKtSecn2).

## Update a package
### Update to a new version

First, take a look at [receipe-organizarion]().
Then change the `<version>` variable and build the package

### Fix a current version
First, take a look at [receipe-organizarion]().
Apply your changes, increment the variable `<release>` by 1 and build the package.

## Testing the packages
TODO

## Create the pull request

**Every package in the pull request should works, at least a little.**

### The title

The title is constructed like that:

For creation
```
Add <package>-<version>
```
For update
```
Update <package>-<old_version> to <version>
```

### Joined file

Join the package file situated in `~/hazel/root/build/<package>-<version>.tar.zst`

### Linked issues

Link any issue in rapport with adding this package

