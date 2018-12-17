Getting started with dfVFS can look challenging at first. This page describes some of the steps we recommend taking.

## I just want to use dfVFS 

Check if the [l2tbinaries](https://github.com/log2timeline/l2tbinaries) project already provide a pre-built version of the dependency. If not try your luck with the [build instructions](https://github.com/log2timeline/dfvfs/wiki/Building).

### MacOS

The [l2tbinaries](https://github.com/log2timeline/l2tbinaries) contains the necessary packages for running plaso. l2tbinaries provides the following branches:

* master; branch intended for the "packaged release" of dfVFS and dependencies;
* dev; branch intended for the "development release" of dfVFS;
* testing; branch intended for testing newly created packages.

The l2tdevtools project provides [an update script](https://github.com/log2timeline/l2tdevtools/wiki/Update-script) to ease the process of keeping the dependencies up to date.

To install the release versions of the dependencies run:

```
PYTHONPATH=. python tools/update.py --preset dfvfs
```

### pip

**Note that dfVFS releases via pip are intended for development use only**

**Note that using pip outside virtualenv is not recommended since it ignores your systems package manager if you aren't comfortable debugging package installation issues, this is not the option for you.**

Create and activate a virtualenv:
```
virtualenv dfvfsenv
cd dfvfsenv
source ./bin/activate
```

Upgrade pip and install dfVFS dependencies:
```
pip install --upgrade pip
pip install dfvfs
```

To deactivate the virtualenv run:
```
deactivate
```

### Ubuntu 14.04, 16.04 or 18.04 LTS

To install dfVFS from the [GIFT Personal Package Archive (PPA)](https://launchpad.net/~gift):
```
sudo add-apt-repository ppa:gift/stable
```

Update and install dfVFS:
```
sudo apt-get update
sudo apt-get install python-dfvfs
```

### Windows

The [l2tbinaries](https://github.com/log2timeline/l2tbinaries) contains the necessary packages for running dfVFS. l2tbinaries provides the following branches:

* master; branch intended for the "packaged release" of dfVFS and dependencies;
* dev; branch intended for the "development release" of dfVFS;
* testing; branch intended for testing newly created packages.

The l2tdevtools project provides [an update script](https://github.com/log2timeline/l2tdevtools/wiki/Update-script) to ease the process of keeping the dependencies up to date. To run:

The script requires [pywin32](https://github.com/mhammond/pywin32/releases) and [Python WMI](https://pypi.python.org/pypi/WMI/).

To install the release versions of the dependencies run:

```
set PYTHONPATH=.

C:\Python27\python.exe tools\update.py --preset dfvfs
```

## I want to develop dfVFS

dfVFS uses the same development process as plaso. Also see: [Developers Guide - Contributing Code](https://plaso.readthedocs.io/en/latest/sources/developer/Developers-Guide.html#contributing-code)
