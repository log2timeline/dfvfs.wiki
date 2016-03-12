# Introduction

This page is intended to give you an introduction into developing Python code using dfvfs.

* First a step-by-step example is provided to create a recursive file hashing script that should work on both a directory or an image file. 
* At bottom are some common troubleshooting tips that others have run into before you.

This page assumes you have at least a basic understanding of programming in Python.

# Recursive file hashing

In this example we create a recursive file hashing script that can be pointed a directory or an image file.

## Initial boiler plate

First let's start with the initial boiler plate:

* the shebang
* the encoding of the source file
* a description of what the script is supposed to do
* the main function skeleton

```
#!/usr/bin/python
# -*- coding: utf-8 -*-
"""Script to recursively calculate a message digest hash for every file."""

from __future__ import print_function
# TODO: add imports here.
import sys


# TODO: add classes here.


def Main():
  """The main program function.

  Returns:
    A boolean containing True if successful or False if not.
  """
  # TODO: add main program logic here.

  return True


if __name__ == '__main__':
  if not Main():
    sys.exit(1)
  else:
    sys.exit(0)
```

## Argument handling

For the program argument handling we'll use argparse.

Add the necessary import:
```
import argparse
```

And to the Main function add code that sets:

* the program description
* a program argument named source

```
  argument_parser = argparse.ArgumentParser(description=(
      u'Calculates a message digest hash for every file in a directory or '
      u'storage media image.'))

  argument_parser.add_argument(
      u'source', nargs=u'?', action=u'store', metavar=u'image.raw',
      default=None, help=(
          u'path of the directory or filename of a storage media image '
          u'containing the file.'))

  options = argument_parser.parse_args()

  if not options.source:
    print(u'Source value is missing.')
    print(u'')
    argument_parser.print_help()
    print(u'')
    return False
```

## Logging

For notifying errors, warnings or debug information we'll use logging.

Add the necessary import:
```
import logging
```

And to the Main function add code that sets:

* the logging configuration

```
  logging.basicConfig(
      level=logging.INFO, format=u'[%(levelname)s] %(message)s')
```

## The recursive hasher class

The Recursive Hasher is the main class that will contain the recursive digest hash calculation code.

Add the necessary import:
```
from dfvfs.helpers import volume_scanner
```

And the recursive hasher class:
```
class RecursiveHasher(volume_scanner.VolumeScanner):
  """Class that recursively calculates message digest hashes of files."""
```

The `VolumeScanner` helper class provides common function to scan for various volume formats in storage media images and devices. A `VolumeScannerMediator` can be used to obtain additional information necessary for the volume detection, e.g. prompting the user for an encryption passphrase.

### The method to retrieve the base path specification

dfVFS uses paths specification and not regular operating system-based paths. dfVFS comes with a path specification [factory class](http://en.wikipedia.org/wiki/Factory_method_pattern) that hides most of the dfVFS internals necessary to create path specifications.

To create the path specification you will need to:

* tell the factory which type of path specification you want to create by passing a **type indicator**;
* pass the required **[Path specification addressing attributes](https://github.com/log2timeline/dfvfs/wiki/Path-specifications)**, e.g. for path specification type OS (operating system) this is a location addressing attribute.

For the recursive hasher we need to determine the base path specification from the source that was passed as an argument to the script, for this we use the `GetBasePathSpec` method provided by `VolumeScanner`.

The volume scanner, which is uses the source scanner, will determine:

* if the source is a device, directory or file;
* when the source is a file if it contains a supported store media image type;
* if the store media image contains a volume system, e.g. a MBR- or GPT-based partition table;
* the location of volumes within the store media image;
* if the volumes contain a supported file system.

### The method to recursively calculate message digest hashes

To recursively calculate message digest hashes we add several class methods to the RecursiveHasher class, namely:

* `CalculateHashes`; which will take the base path specification and recursively calculate message digest hashes;
* `_CalculateHashesFileEntry`; which will take a dfVFS file entry object and recursively calculate message digest hashes;
* `_CalculateHashFileEntry`; which will take a dfVFS file entry object and calculates a MD5 (message digest) hash of the corresponding file data.

In the `CalculateHashes` method the dfVFS resolver is used to resolve a path specification into a file system and file entry object.

* The file system object is used in `_CalculateHashesFileEntry` method to join path segments to create a represent-able version of the operating system path or path within the image.
* The file entry object is used to recurs through the file entry hierarchy.

Add the necessary import:
```
from dfvfs.resolver import resolver
```

Add a class method to recursively calculate the message digest hashes given a base path specification.
```
  def CalculateHashes(self, base_path_specs, output_writer):
    """Recursive calculates hashes starting with the base path specification.

    Args:
      base_path_specs: a list of source path specification (instances
                       of dfvfs.PathSpec).
      output_writer: the output writer (instance of StdoutWriter).
    """
    for base_path_spec in base_path_specs:
      file_system = resolver.Resolver.OpenFileSystem(base_path_spec)
      file_entry = resolver.Resolver.OpenFileEntry(base_path_spec)
      if file_entry is None:
        logging.warning(
            u'Unable to open base path specification:\n{0:s}'.format(
                base_path_spec.comparable))
        continue

      self._CalculateHashesFileEntry(
          file_system, file_entry, u'', output_writer)
```

Add a class method to recursively calculate the message digest hashes given a file entry object.
```
  def _CalculateHashesFileEntry(
      self, file_system, file_entry, parent_full_path, output_writer):
    """Recursive calculates hashes starting with the file entry.

    Args:
      file_system: the file system (instance of dfvfs.FileSystem).
      file_entry: the file entry (instance of dfvfs.FileEntry).
      parent_full_path: the full path of the parent file entry.
      output_writer: the output writer (instance of StdoutWriter).
    """
    # Since every file system implementation can have their own path
    # segment separator we are using JoinPath to be platform and file system
    # type independent.
    full_path = file_system.JoinPath([parent_full_path, file_entry.name])
    if file_entry.IsFile():
      hash_value = self._CalculateHashFileEntry(file_entry)
      output_writer.WriteFileHash(full_path, hash_value)

    for sub_file_entry in file_entry.sub_file_entries:
      self._CalculateHashesFileEntry(
          file_system, sub_file_entry, full_path, output_writer)
```

Add the necessary import:
```
import hashlib
```

Add a class constant to define the read buffer size:
```
  # Class constant that defines the default read buffer size.
  _READ_BUFFER_SIZE = 32768
```

In the `_CalculateHashFileEntry` method the file-like object is obtained from the file entry object by calling it's GetFileObject method. Note that the file-like is opened on return and that an explicit close of the file-like object removes it from the resolver cache (if used).

Add a class method to calculate the MD5 message digest hash given a file entry object.
```
  def _CalculateHashFileEntry(self, file_entry):
    """Calculates a message digest hash of the data of the file entry.

    Args:
      file_entry: the file entry (instance of dfvfs.FileEntry).
    """
    hash_context = hashlib.md5()
    file_object = file_entry.GetFileObject()

    data = file_object.read(self._READ_BUFFER_SIZE)
    while data:
      hash_context.update(data)
      data = file_object.read(self._READ_BUFFER_SIZE)

    file_object.close()
    return hash_context.hexdigest()
```

## The stdout output writer class

To abstract the output writing we define an output writer class. In this example we only show the stdout output writer but the abstraction allows to easily implement support writing to e.g. a SQLite database.

```
class StdoutWriter(object):
  """Class that defines a stdout output writer."""

  def Open(self):
    """Opens the output writer object.

    Returns:
      A boolean containing True if successful or False if not.
    """
    return True

  def Close(self):
    """Closes the output writer object."""
    pass

  def WriteFileHash(self, path, hash_value):
    """Writes the file path and hash value to stdout.

    Args:
      path: the path of the file.
      hash_value: the message digest hash calculated over the file data.
    """
    print(u'{0:s}\t{1:s}'.format(hash_value, path))
```

## Connecting the dots

What remains now is to connect the dots and add the program logic to the Main function.

```
  output_writer = StdoutWriter()

  if not output_writer.Open():
    print(u'Unable to open output writer.')
    print(u'')
    return False

  return_value = True
  recursive_hasher = RecursiveHasher()

  try:
    base_path_spec = recursive_hasher.GetBasePathSpec(options.source)

    recursive_hasher.CalculateHashes(base_path_spec, output_writer)

    print(u'')
    print(u'Completed.')

  except KeyboardInterrupt:
    return_value = False

    print(u'')
    print(u'Aborted by user.')

  output_writer.Close()

  return return_value
```

# Troubleshooting

To determine what attributes and members a certain dfVFS object provides. Start an interactive Python shell, e.g.
```
python
```

And e.g. to determine the attributes and members of TSKFileEntry run:
```
from dfvfs.vfs import tsk_file_entry
help(tsk_file_entry.TSKFileEntry)
```

## Path specifications

`Factory.NewPathSpec` in path_spec/factory.py returns:

```
ValueError: Unused keyword arguments.
```

PathSpec does not allow you to pass unused keyword argument. If you get this error that means PathSpec detected one or more unsupported (or unused) keyword arguments. Also see: [Path specifications](https://github.com/log2timeline/dfvfs/wiki/Path-specifications).

# More information

Other code that implements dfVFS that can be used as an example:

* [winevt-kb: extract.py](https://github.com/libyal/winevt-kb/blob/master/extract.py)
* [winreg-kb](https://github.com/libyal/winreg-kb)
