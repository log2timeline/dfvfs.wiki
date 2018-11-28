dfVFS, or Digital Forensics Virtual File System, provides read-only access to file-system objects from various storage media types and file formats. The goal of dfVFS is to provide a generic interface for accessing file-system objects, for which it uses several back-ends that provide the actual implementation of the various storage media types, volume systems and file systems.

dfVFS originates from the [Plaso project](https://github.com/log2timeline/plaso) and is also based on ideas from the [GRR project](https://github.com/google/grr). It was largely rewritten and made into a stand-alone project to provide more flexibility and allow other projects to make use of the VFS functionality. dfVFS originally was named PyVFS, but that name conflicted with another project.

dfVFS is currently implemented as a Python module. A packaged version can be found on the [Downloads](https://github.com/log2timeline/dfvfs/releases) page.

**Note that is project is a continuous work in progress.**

For more information see:

* [Getting Started](https://github.com/log2timeline/dfvfs/wiki/Getting-started)
* [How to build from source](https://github.com/log2timeline/dfvfs/wiki/Building)
* [Downloads](https://github.com/log2timeline/dfvfs/releases)
* [Roadmap](https://github.com/log2timeline/dfvfs/wiki/Roadmap)

### Project status

[Travis-CI](https://travis-ci.org/) | [AppVeyor](https://ci.appveyor.com) | [Codecov](https://codecov.io/) | [PyPI](https://pypi.python.org/pypi)
--- | --- | --- | --- 
[![build status](https://travis-ci.org/log2timeline/dfvfs.svg?branch=master)](https://travis-ci.org/log2timeline/dfvfs) | [![Build status](https://ci.appveyor.com/api/projects/status/800yjlfrkad6n21f/branch/master?svg=true)](https://ci.appveyor.com/project/Log2timeline/dfvfs/branch/master) | [![codecov](https://codecov.io/gh/log2timeline/dfvfs/branch/master/graph/badge.svg)](https://codecov.io/gh/log2timeline/dfvfs) | [![PyPI version](https://badge.fury.io/py/dfvfs.svg)](https://badge.fury.io/py/dfvfs)

### Supported Formats

The information below is based of version 20180831

#### Storage media types

* EWF (EWF-E01, EWF-Ex01, EWF-S01) (Requires: [libewf/pyewf](https://github.com/libyal/libewf))
* QCOW version 1, 2, 3 (Requires: [libqcow/pyqcow](https://github.com/libyal/libqcow))
  * currently no differential image support
* Storage Media device (Requires: [libsmdev/pysmdev](https://github.com/libyal/libsmdev))
* (split) Storage Media RAW (Requires: [libsmraw/pysmraw](https://github.com/libyal/libsmraw))
* VHD (Requires: [libvhdi/pyvhdi](https://github.com/libyal/libvhdi))
  * differential image support as of version 20160428
* VMDK (Requires: [libvmdk/pyvmdk](https://github.com/libyal/libvmdk))
  * currently no differential image support

#### Volume systems

* Apple Partition Map (APM) (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* Apple File System (APFS) container version 2 (Requires: [libfsapfs/pyfsapfs](https://github.com/libyal/libfsapfs))
  * as of dfVFS 20181124
* BitLocker Disk Encryption (BDE) (Requires: [libbde/pybde](https://github.com/libyal/libbde))
  * AES-XTS variant not supported yet
* FileVault Disk Encryption (FVDE) (or FileVault 2) (Requires: [libfvde/pyfvde](https://github.com/libyal/libfvde))
* GPT (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* LVM (Requires: [libvslvm/pyvslvm](https://github.com/libyal/libvslvm))
  * At the moment only single physical volume LVM support
* MBR (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* Volume Shadow Snapshots (VSS) (Requires: [libvshadow/pyvshadow](https://github.com/libyal/libvshadow))

#### File systems

* Apple File System (APFS) version 2 (Requires: [libfsapfs/pyfsapfs](https://github.com/libyal/libfsapfs))
  * as of dfVFS 20181124
* ext version 2, 3, 4 (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* FAT (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* HFS, HFS+, HFSX (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* NTFS version 3 (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk) or [libfsntfs/pyfsntfs](https://github.com/libyal/libfsntfs))
* UFS version 1, 2 (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))

**TODO add more detail here regarding FAT and other supported FS**

#### Compressed stream file types

* bzip2
* gzip
* lzma
* xz
* zlib (both zlib-DEFLATE and raw-DEFLATE)

#### Encoded stream file types

* base16
* base32
* base64

#### Encrypted stream file types

* AES-CBC, AES-CFB, AES-ECB, AES-OFB (Requires: [pycrypto](https://www.dlitz.net/software/pycrypto/))
* Blowfish (Requires: [pycrypto](https://www.dlitz.net/software/pycrypto/))
* DES3 (Requires: [pycrypto](https://www.dlitz.net/software/pycrypto/))
* RC4 (Requires: [pycrypto](https://www.dlitz.net/software/pycrypto/))

#### Archive file types

* cpio
* tar
* zip

#### Other file types

* blob stored in SQlite