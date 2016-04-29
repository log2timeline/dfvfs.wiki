This page contains detailed instructions on how to build and install dependencies on Windows.

There are multiple ways to install the dependencies on Windows:

* Prepackaged dependencies;
* Using the [log2timeline devtools](https://github.com/log2timeline/devtools) to batch build most of the dependencies;
* Manual build of the dependencies.

## Prepackaged dependencies

Prepackaged versions of the dependencies can be found here: https://github.com/log2timeline/l2tbinaries

The l2tdevtools project provides [an update script](https://github.com/log2timeline/l2tdevtools/wiki/Update-script) to ease the process of keeping the dependencies up to date.

The script requires [Python WMI](https://pypi.python.org/pypi/WMI/).

To run:
```
set PYTHONPATH=.
C:\Python27\python.exe tools\update.py --preset=dfvfs
```

## Batch build

Set up the [l2tdevtools build script](https://github.com/log2timeline/l2tdevtools/wiki/Build-script) and run:
```
set PYTHONPATH=.
C:\Python27\python.exe tools\build.py --preset=dfvfs msi
```

**Note that the build script is currently still work in progress, but it will build most of the dependencies.**

## Manual build

For ease of maintenance the following instructions use as much MSI package files as possible via "Programs and Features". Note that the resulting MSI files are not intended for public redistribution.

**Note that when making MSI packages, make sure the remove the previous versions before installing the newer version.**

Alternative installation methods like installing directly from source, using easy_install or pip are [not recommended](https://stackoverflow.com/questions/3220404/why-use-pip-over-easy-install) because when not maintained correctly they can mess up your setup more easily than using MSIs. E.g. easy_installer and pip do not always remove older versions, e.g. when upgrading IPython 0.13 to 1.1, though Python distutil generated MSI packages don't detect and remove previous versions either it is less likely you'll end up with multiple different versions of the same package installed side-by-side.

### Build essentials

Make sure the necessary building tools and development packages are installed on the system:

* [Python 2.7 Windows installation](http://python.org/download/)
* [Python setup tools](http://pypi.python.org/pypi/setuptools/)
* Microsoft Visual Studio 2008 or later

**Note that plaso itself is platform independent but if you use a 64-bit version of Python all of the dependencies should be compiled as 64-bit.**

To build dfvfs with Microsoft Visual Studio you'll need to install Microsoft Visual Studio 2008 (or later). The express version or [Microsoft Visual C++ Compiler for Python 2.7](http://www.microsoft.com/en-us/download/details.aspx?id=44266) is sufficient. Note that if you want to build a 64-bit version with the express version you'll need at least 2010.

First create a build root directory:
```
C:\dfvfs-build\
```

### Python modules

The following instructions apply to the following dependencies:

Name | Download URL | Comments | Dependencies
--- | --- | --- | --- 
construct | https://pypi.python.org/pypi/construct#downloads | latest 2.x version | six
pycrypto | https://pypi.python.org/pypi/pycrypto#downloads | |
six | https://pypi.python.org/pypi/six#downloads | |

#### Building a MSI

Setup.py allows you to easily build an MSI in most cases. This paragraph contains a generic description of building a MSI so we do not have to repeat this for every dependency.

To build an MSI file from package-1.0.0.tar.gz run the following commands from the build root directory.

First extract the package:
```
tar zxvf package-1.0.0.tar.gz
```

If you are not familiar with extracting tar files on Windows see: [How to unpack a tar file in Windows](https://wiki.haskell.org/How_to_unpack_a_tar_file_in_Windows)

Next change into the package source directory and have setup.py build a MSI:
```
cd package-1.0.0\
C:\Python27\python.exe setup.py bdist_msi
```

This will create a MSI in the dist sub directory e.g.:
```
dist\package-1.0.0.win32.msi
```

Note that the actual MSI file name can vary per package.

To install the MSI from the command line:
```
msiexec.exe /i dist\package-1.0.0.win32.msi /q
```

### libyal

The following instructions apply to the following dependencies:

Name | Download URL | Comments | Dependencies
--- | --- | --- | --- 
libbde | https://github.com/libyal/libbde | | dokan
libewf | https://github.com/libyal/libewf | | dokan, zlib
libfsntfs | https://github.com/libyal/libfsntfs | | 
libfwnt | https://github.com/libyal/libfwnt | | 
libqcow | https://github.com/libyal/libqcow | | dokan, zlib
libsigscan | https://github.com/libyal/libsigscan | |
libsmdev | https://github.com/libyal/libsmdev | |
libsmraw | https://github.com/libyal/libsmraw | | dokan
libvhdi | https://github.com/libyal/libvhdi | | dokan
libvmdk | https://github.com/libyal/libvmdk | | dokan, zlib
libvshadow | https://github.com/libyal/libvshadow | | dokan
libvslvm | https://github.com/libyal/libvslvm | | dokan

Install the following dependencies for building libyal:

* zlib
* bzip2
* dokan

**TODO: describe building dependencies.**

Since the build process for the libyal libraries is very similar, the following paragraph provides building libqcow as an example. For more details see the build instructions of the individual projects e.g. https://github.com/libyal/libqcow/wiki/Building.

Note that there is also a script to batch build the libyal dependencies more information here: https://code.google.com/p/libyal/wiki/LibyalBuild

#### Example: libqcow and Python-bindings

Download the latest source package from: https://github.com/libyal/libqcow/releases

Extract the source package:
```
tar xfv libqcow-alpha-20150105.tar.gz
```

Open the Microsoft Visual Studio 2008 solution file:
```
C:\plaso-build\libqcow-20150105\msvcspp\libqcow.sln
```

Build the solution.

For information on how to create a 64-bit build on Visual Studio 2010 express also see the section about [Microsoft Visual Studio 2010 express and 64-bit compilation](https://github.com/log2timeline/plaso/wiki/Dependencies-Windows#microsoft-visual-studio-2010-express-and-64-bit-compilation).

To build the MSI file run the following commands from the build root directory:
```
cd libqcow-20150105\pyqcow\
C:\Python27\python.exe setup.py bdist_msi
cd ..\..
```

This will create a MSI in the dist sub directory e.g.:
```
dist\pyqcow-20150105.1.win32-py2.7.msi
```

Install the MSI.