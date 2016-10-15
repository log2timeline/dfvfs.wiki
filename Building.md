# Introduction

The dfVFS source code can be build using [Python distutils](http://docs.python.org/distutils/), which support building a MSI and RPM.

Or directly packaged with different package managers:

* Using Debian package tools (DEB)
* Using Mac OS X package tools (PKG)
* Using Python pip

# Dependencies

dfVFS depends on various other projects to provide format support. These currently are:

* Python 2.7 with built-in zlib, bzip2, tar support.
* [six](https://pypi.python.org/pypi/six/)
* [construct](http://construct.readthedocs.org/en/latest/)
* [pytsk](https://github.com/py4n6/pytsk), which wraps [The SleuthKit](http://www.sleuthkit.org/sleuthkit/index.php)
* [pycrypto](https://www.dlitz.net/software/pycrypto/)
* Various libyal libraries:
  * [libbde](https://github.com/libyal/libbde)
  * [libewf](https://github.com/libyal/libewf)
  * [libfsntfs](https://github.com/libyal/libfsntfs)
  * [libfvde](https://github.com/libyal/libfvde)
  * [libfwnt](https://github.com/libyal/libfwnt)
  * [libqcow](https://github.com/libyal/libqcow)
  * [libsigscan](https://github.com/libyal/libsigscan)
  * [libsmdev](https://github.com/libyal/libsmdev)
  * [libsmraw](https://github.com/libyal/libsmraw)
  * [libvhdi](https://github.com/libyal/libvhdi)
  * [libvmdk](https://github.com/libyal/libvmdk)
  * [libvshadow](https://github.com/libyal/libvshadow)
  * [libvslvm](https://github.com/libyal/libvslvm)

The check dependencies utility scripts provides an easy means to check if all dependencies are available.
```
python utils/check_dependencies.py
```

```
Checking availability and versions of dfVFS dependencies.
[OK]		six version: 1.2.0
[OK]		construct version: 2.5.2
[OK]		SleuthKit version: 4.1.3
[OK]		pytsk3 version: 20140217
[OK]		libbde (pybde) version: 20140531
[INFO]		libewf (pyewf) version: 20140228 installed, version: 20140227 available.
[INFO]		libqcow (pyqcow) version: 20131204 installed, version: 20140317 available.
[OK]		libsigscan (pysigscan) version: 2015012
[OK]		libsmdev (pysmdev) version: 20140323
[OK]		libsmraw (pysraw) version: 20140621
[INFO]		libvhdi (pyvhdi) version: 20131210 installed, version: 20140317 available.
[OK]		libvmdk (pyvmdk) version: 20140421
[OK]		libvshadow (pyvshadow) version: 20131209
```

Check if the [l2tbinaries](https://github.com/log2timeline/l2tbinaries) project already provide a pre-built version of the dependency. If not try your luck with the build instructions mentioned in the following sections.

## six

See [plaso's build instructions](https://github.com/log2timeline/plaso/wiki) on how to build and install six.

## construct

See [plaso's build instructions](https://github.com/log2timeline/plaso/wiki) on how to build and install construct.

## pytsk and SleuthKit

See: [pytsk: Building](https://github.com/py4n6/pytsk/wiki/Building)

## libyal

The following instructions apply to the following dependencies:

Name | Download URL | Comments | Dependencies
--- | --- | --- | --- 
libbde | https://github.com/libyal/libbde | [Building](https://github.com/libyal/libbde/wiki/Building) | dokan
libewf | https://github.com/libyal/libewf | [Building](https://github.com/libyal/libewf/wiki/Building) | dokan, zlib
libfsntfs | https://github.com/libyal/libfsntfs | [Building](https://github.com/libyal/libfsntfs/wiki/Building) | 
libfvde | https://github.com/libyal/libfvde | [Building](https://github.com/libyal/libfvde/wiki/Building) | dokan, zlib
libfwnt | https://github.com/libyal/libfwnt | [Building](https://github.com/libyal/libfwnt/wiki/Building) | 
libqcow | https://github.com/libyal/libqcow | [Building](https://github.com/libyal/libqcow/wiki/Building) | dokan, zlib
libsigscan | https://github.com/libyal/libsigscan | [Building](https://github.com/libyal/libsigscan/wiki/Building) |
libsmdev | https://github.com/libyal/libsmdev | [Building](https://github.com/libyal/libsmdev/wiki/Building) |
libsmraw | https://github.com/libyal/libsmraw | [Building](https://github.com/libyal/libsmraw/wiki/Building) | dokan
libvhdi | https://github.com/libyal/libvhdi | [Building](https://github.com/libyal/libvhdi/wiki/Building) | dokan
libvmdk | https://github.com/libyal/libvmdk | [Building](https://github.com/libyal/libvmdk/wiki/Building) | dokan, zlib
libvshadow | https://github.com/libyal/libvshadow | [Building](https://github.com/libyal/libvshadow/wiki/Building) | dokan

# Building

dfVFS uses [Python distutils](http://docs.python.org/distutils/).

You can obtain dfvfs by checking the source out of git repository:
```
git clone https://github.com/log2timeline/dfvfs.git
```

If you're running git on Windows make sure you have autocrlf turned off otherwise the tests using the test text files will fail.
```
git config --global core.autocrlf false
```

To build dfVFS run:
```
python setup.py build
```

To install run:
```
sudo python setup.py install
```

On Windows sudo is not available so run the command without it but make sure you can write to the Python site-packages (or equivalent) directory. On Windows it might be easier to build and install a MSI package.

## Building a distributable source package

To build a distributable source package run:
```
python setup.py sdist
```

This will create a tar.gz file in the dist sub directory, e.g.
```
dist/dfvfs-20140102.tar.gz
```

## Building a MSI package

To build a msi package run:
```
python setup.py bdist_msi
```

This will create a msi file in the dist sub directory, e.g.
```
dist\dfvfs-20140102.1.win32-py2.7.msi
```

## Building a RPM package

To build a rpm package run:
```
python setup.py bdist_rpm
```

This will create a rpm file in the dist sub directory, e.g.
```
dist/dfvfs-20140102-1.noarch.rpm
```

To install run:
```
sudo rpm -ivh dist/dfvfs-20140102-1.noarch.rpm
```

# Using Debian package tools (DEB)

Distutils has no build-in support for building dpkg (deb) packages.

To build a dpkg package run:
```
cd dfvfs
cp -rf config/dpkg/ debian
dpkg-buildpackage -rfakeroot
cd ..
```

This will create a deb file in the current directory, e.g.
```
python-dfvfs_20140102-1_all.deb
```

To install run:
```
sudo dpkg -i python-dfvfs_20140102-1_all.deb
```

# Using Mac OS X package tools (PKG)

pkgbuild can be used to create a Mac OS X package.

The following instructions show how to build dfvfs.pkg and dfvfs.dmg from the command line.

First build dfvfs:
```
/usr/bin/python setup.py build
```

Next install the build files
```
/usr/bin/python setup.py install --root $PWD/tmp
```

If you are planning to distribute dfvfs.pkg make sure it contains a copy of the APL license:
```
find $PWD/tmp -type d -name \*.egg-info -exec cp LICENSE {} \;
```

To create the package (directory):
```
pkgbuild --root $PWD/tmp --identifier com.github.log2timeline.dfvfs --version <version> --ownership recommended ../dfvfs-<version>.pkg
```

To create a distributable disk image:
```
hdiutil create ../dfvfs-<version>.dmg -srcfolder ../dfvfs-<version>.pkg -fs HFS+
```

# Using Python pip

**Note that using pip outside virtualenv is not recommended since it ignores your systems package manager.**

To install dfvfs using pip run:
```
pip install --upgrade pip
curl -O https://raw.githubusercontent.com/log2timeline/dfvfs/master/requirements.txt
pip install -r requirements.txt
pip install dfvfs
```