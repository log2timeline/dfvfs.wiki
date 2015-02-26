dfVFS, or Digital Forensics Virtual File System, provides read-only access to file-system objects from various storage media types and file formats. The goal of dfVFS is to provide a generic interface for accessing file-system objects, for which it uses several back-ends that provide the actual implementation of the various storage media types, volume systems and file systems.

dfVFS originates from the [Plaso project](https://github.com/log2timeline/plaso) and is also based on ideas from the [GRR project](https://github.com/google/grr). It was largely rewritten and made into a stand-alone project to provide more flexibility and allow other projects to make use of the VFS functionality. dfVFS originally was named PyVFS, but that name conflicted with another project.

dfVFS is currently implemented as a Python module. A packaged version can be found on the [Downloads](https://github.com/log2timeline/dfvfs/releases) page.

**Note that is project is a continuous work in progress.**

For more information see:

* [How to build from source](https://github.com/log2timeline/dfvfs/wiki/Building)
* [Downloads](https://github.com/log2timeline/dfvfs/releases)

### Project status
[Travis-CI](https://travis-ci.org/) | [AppVeyor](https://ci.appveyor.com) | [Coveralls](https://coveralls.io/)
--- | --- | --- 
[![build status](https://travis-ci.org/log2timeline/dfvfs.svg?branch=master)](https://travis-ci.org/log2timeline/dfvfs) | N/A | [![Coverage Status](https://coveralls.io/repos/log2timeline/dfvfs/badge.svg?branch=master)](https://coveralls.io/r/log2timeline/dfvfs?branch=master)

### Storage media types
Supported:

* EWF (EWF-E01, EWF-Ex01, EWF-S01) (Requires: [libewf/pyewf](https://github.com/libyal/libewf))
* QCOW version 1, 2, 3 (Requires: [libqcow/pyqcow](https://github.com/libyal/libqcow))
* Storage Media device (Requires: [libsmdev/pysmdev](https://github.com/libyal/libsmdev))
* (split) Storage Media RAW (Requires: [libsmraw/pysmraw](https://github.com/libyal/libsmraw))
* VHD (Requires: [libvhdi/pyvhdi](https://github.com/libyal/libvhdi))
* VMDK (Requires: [libvmdk/pyvmdk](https://github.com/libyal/libvmdk))

**Note that at the moment differential images are not supported.**

### Volume systems
Supported:

* APM (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* BitLocker (BDE) (Requires: [libbde/pybde](https://github.com/libyal/libbde))
* GPT (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* MBR (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* VSS (Requires: [libvshadow/pyvshadow](https://github.com/libyal/libvshadow))

Planned:

* FileVault2 (CoreStorage) (Requires: [libfvde/pyfvde](https://github.com/libyal/libfvde))
* LDM
* LUKS (Requires: [libluksde/pyluksde](https://github.com/libyal/libluksde))
* Linux LVM version 1, 2 (Requires: [libvslvm/pyvslvm](https://github.com/libyal/libvslvm))
* Software Raid

### File systems
Supported file systems:

* ext version 2, 3, 4 (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* FAT (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* HFS, HFS+, HFSX (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* NTFS version 3 (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))
* UFS version 1, 2 (Requires: [libtsk](https://github.com/sleuthkit/sleuthkit/)/[pytsk](https://github.com/py4n6/pytsk))

**TODO add more detail here regarding FAT and other supported FS**

### Compressed stream file types
Supported:

* bzip2
* gzip
* zlib (both zlib-DEFLATE and raw-DEFLATE)

### Encoded stream file types
Supported:

* base16
* base32
* base64

Planned:

* base64 web

### Archive file types
Supported:

* tar
* zip

Planned:

* EWF-L01 and EWF-Lx01 (Requires: [libewf/pyewf](https://github.com/libyal/libewf))

### Features
Planned:

* Support for recovered files
* Support for NTFS ADS
* Support for NTFS MFT attributes
* Support for HFS forks
* Replace monolithic stat with file entry attributes solution