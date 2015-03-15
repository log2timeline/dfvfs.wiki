This page contains ideas for the dfVFS roadmap.

The previous version of the roadmap can be found [here](https://docs.google.com/spreadsheets/d/18I-jgTbXcveUAPb46X-0BpDfgxrnVO0T1WXsuGv02oQ/edit#gid=1)

### Core

* Replace monolithic stat with file entry attributes solution
* Migration to SleuthKit 4.2 (assumed the new version is released)

### Storage media types
Improvements:

* Add differential image (parent image file) support:
  * QCOW
  * VHDI
  * VMDK
* Add snapshot support
  * QCOW
  * VMDK

Add format support for:

* AFF 1 - 3
* AFF 4
* Mac OS X disk image formats
  * dmg
  * Mac OS X sparse bundle
  * Mac OS X sparse image
* Parallels
* SGZIP
* VDI

### Volume systems
Add format support for:

* FileVault 1
* FileVault2 (CoreStorage) (Requires: [libfvde/pyfvde](https://github.com/libyal/libfvde))
* LDM
* LUKS (Requires: [libluksde/pyluksde](https://github.com/libyal/libluksde))
* Linux LVM version 1, 2 (Requires: [libvslvm/pyvslvm](https://github.com/libyal/libvslvm))
* Linux Software Raid

SleuthKit support is currently limited, improve support for:

* APM
* GPT
* MBR

### File systems
Improvements:

* Support for recovered files
* Support for NTFS ADS
* Support for NTFS MFT attributes
* Support for HFS forks

Add format support for:

* NTFS - EFS
* ExFat
* ReFS
* Linux-based XFS

SleuthKit support is currently limited, improve support for:

* ext4

### Compressed stream file types
Add format support for:

* COMPRESS (.Z)
* LZMA
* XZ

### Encoded stream file types
Add format support for:

* base64 web

### Encryped stream file types

* AES (Pythonize libcaes?)

### Archive file types
Add format support for:

* AD1
* ARC
* ARJ
* CAB
* EWF-L01 and EWF-Lx01 (Requires: [libewf/pyewf](https://github.com/libyal/libewf))
* LZA
* RAR
* X-Ways Containers (is this an archive file?)
