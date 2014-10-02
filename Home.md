dfVFS, or Digital Forensics Virtual File System, provides read-only access to file-system objects from various storage media types and file formats. The goal of dfVFS is to provide a generic interface for accessing file-system objects, for which it uses several back-ends that provide the actual implementation of the various storage media types, volume systems and file systems.

dfVFS originates from the [Plaso project](https://github.com/log2timeline/plaso) and is also based on ideas from the [GRR project](https://github.com/google/grr). It was largely rewritten and made into a stand-alone project to provide more flexibility and allow other projects to make use of the VFS functionality. dfVFS originally was named PyVFS, but that name conflicted with another project.

dfVFS is currently implemented as a Python module. A packaged version can be found on the [Downloads](https://googledrive.com/host/0B3fBvzttpiiSZTI3MWV6di1fRDg/) page.

**Note that is project is a continuous work in progress.**

For more information see:
* [How to build from source](https://github.com/log2timeline/dfvfs/wiki/Building)
* [Downloads](https://googledrive.com/host/0B3fBvzttpiiSZTI3MWV6di1fRDg/)

### Storage media types
Supported:
* EWF (EWF-E01, EWF-Ex01, EWF-S01) (Requires: [libewf/pyewf](https://github.com/libyal/libewf))
* QCOW version 1, 2 (Requires: [libqcow/pyqcow](https://github.com/libyal/libqcow))
* Storage Media device (Requires: [libsmdev/pysmdev](https://github.com/libyal/libsmdev))
* (split) Storage Media RAW (Requires: [libsmraw/pysmraw](https://github.com/libyal/libsmraw))
* VHD (Requires: [libvhdi/pyvhdi](https://github.com/libyal/libvhdi))
* VMDK (Requires: [libvmdk/pyvmdk](https://github.com/libyal/libvmdk))

**Note that at the moment differential images are not supported.**

### Volume systems
Supported:
* APM (Requires: libtsk/pytsk3)
* BitLocker (BDE) (Requires: libbde/pybde)
* GPT (Requires: libtsk/pytsk3)
* MBR (Requires: libtsk/pytsk3)
* VSS (Requires: libvshadow/pyvshadow)

Planned:
* FileVault2 (CoreStorage) (Requires: libfvde/pyfvde)
* LDM
* LUKS (Requires: libluksde/pyluksde)
* Linux LVM version 1, 2 (Requires: libvslvm/pyvslvm)
* Software Raid

### File systems
Supported file systems:
* ext version 2, 3, 4 (Requires: libtsk/pytsk3)
* FAT (Requires: libtsk/pytsk3)
* HFS, HFS+, HFSX (Requires: libtsk/pytsk3)
* NTFS version 3 (Requires: libtsk/pytsk3)
* UFS version 1, 2 (Requires: libtsk/pytsk3)

**TODO add more detail here regarding FAT and other supported FS**

### Compressed stream file types
Supported:
* bzip2
* gzip
* zlib (both zlib-DEFLATE and raw-DEFLATE)

### Archive file types
Supported:
* tar
* zip

Planned:
* EWF-L01 and EWF-Lx01 (Requires: libewf/pyewf)

### Features
Planned:
* Support for recovered files
* Support for NTFS ADS
* Support for NTFS MFT attributes
* Support for HFS forks
* Replace monolithic stat with file entry attributes solution