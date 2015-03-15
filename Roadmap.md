This page contains ideas for the dfVFS roadmap:

### Core

* Replace monolithic stat with file entry attributes solution

### Storage media types

* Add differential image (parent image file) support:
  * QCOW
  * VHDI
  * VMDK
* Add snapshot support
  * QCOW
  * VMDK

### Volume systems
Add format support for:

* FileVault 1
* FileVault2 (CoreStorage) (Requires: [libfvde/pyfvde](https://github.com/libyal/libfvde))
* LDM
* LUKS (Requires: [libluksde/pyluksde](https://github.com/libyal/libluksde))
* Linux LVM version 1, 2 (Requires: [libvslvm/pyvslvm](https://github.com/libyal/libvslvm))
* Linux Software Raid
* Mac OS X disk image formats

SleuthKit support is currently limited, improve support for:

* APM
* GPT
* MBR

### File systems

* Support for recovered files
* Support for NTFS ADS
* Support for NTFS MFT attributes
* Support for HFS forks

### Compressed stream file types
Add format support for:

* COMPRESS (.Z)
* LZMA
* XZ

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
