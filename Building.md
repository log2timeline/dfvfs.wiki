# Dependencies

dfVFS depends on various other projects to provide support for various image types, volume system and file systems.

An up to date list of dependencies can be found in [dependencies.ini](https://github.com/log2timeline/dfvfs/blob/master/dependencies.ini)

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