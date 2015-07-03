# Introduction
This page is intended to give you an introduction into developing Python code using dfvfs.

* First a step-by-step example is provided to create a recursive file hashing script that should work on both a directory or an image file. 
* At bottom are some common troubleshooting tips that others have run into before you.

This page assumes you have at least a basic understanding of programming in Python.

# Recursive file hashing - part 1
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

```
class RecursiveHasher(object):
  """Class that recursively calculates message digest hashes of files."""
```

### The method to retrieve the base path specification
Since dfVFS uses paths specification and not regular operating system-based path we need to determine the base path specification from the source that was passed as an argument to the script. For this we add the GetBasePathSpec function to RecursiveHasher class.

Add the necessary imports:
```
import os
import stat
```

And add the function preamble with a check if the source path exists at all.
```
  def GetBasePathSpec(self, source_path):
    """Determines the base path specification.

    Args:
      source_path: the source path.

    Returns:
      The base path specification (instance of dfvfs.PathSpec).

    Raises:
      RuntimeError: if the source path does not exists, or if the source path
                    is not a file or directory, or if the format of or within
                    the source file is not supported.
    """
    if not os.path.exists(source_path):
      raise RuntimeError(u'No such source: {0:s}.'.format(source_path))

    # TODO: determine the path specification.

    return path_spec
```

Next we would like to know if source path points to a file or a directory and bail out otherwise.

```
    stat_info = os.stat(source_path)

    if (not stat.S_ISDIR(stat_info.st_mode) and
        not stat.S_ISREG(stat_info.st_mode)):
      raise RuntimeError(
          u'Unsupported source: {0:s} not a file or directory.'.format(
              source_path))

    if stat.S_ISDIR(stat_info.st_mode):
      # TODO: determine the path specification for a directory.

    elif stat.S_ISREG(stat_info.st_mode):
      # TODO: determine the path specification for a "regular" file.
```

If we are dealing with directory we only need to convert the operation system-based path into a dfVFS path specification. dfVFS comes with a path specification [factory class](http://en.wikipedia.org/wiki/Factory_method_pattern) that hides most of the dfVFS internals necessary to create path specifications.

To create the path specification you will need to:

* tell the factory which type of path specification you want to create by passing a **type indicator**;
* pass the required **[Path specification addressing attributes](https://github.com/log2timeline/dfvfs/wiki/Path-specifications)**, e.g. for path specification type OS (operating system) this is a location addressing attribute.

Add the necessary imports:
```
from dfvfs.lib import definitions
from dfvfs.path import factory as path_spec_factory
```

And add code that:

* uses the dfVFS path specification factory to create a new operating system path specification.

```
    if stat.S_ISDIR(stat_info.st_mode):
      path_spec = path_spec_factory.Factory.NewPathSpec(
          definitions.TYPE_INDICATOR_OS, location=source_path)
```

Handling a file-based source is a bit more complex. For this we need to:

* determine if the file is a supported store media image type;
* determine if the store media image contains a volume system, e.g. a MBR-based partition table;
* determine the location of volumes within the store media image;
* determine if the volumes contain a supported file system.

For the sake of the example we are limiting ourselves to these steps.

Luckily for us dfVFS comes with a format analyzer that helps in detecting supported storage media image types, volume systems and file systems.

Add the necessary imports:
```
from dfvfs.analyzer import analyzer
from dfvfs.lib import raw
```

And add code that:

* uses the dfVFS path specification factory to create a new operating system path specification;
* uses the dfVFS format analyzer to look for supported storage media types;

```
    if stat.S_ISREG(stat_info.st_mode):
      path_spec = path_spec_factory.Factory.NewPathSpec(
          definitions.TYPE_INDICATOR_OS, location=source_path)

      type_indicators = analyzer.Analyzer.GetStorageMediaImageTypeIndicators(
          path_spec)

      if len(type_indicators) > 1:
        raise RuntimeError((
            u'Unsupported source: {0:s} found more than one storage media '
            u'image types.').format(source_path))

      if len(type_indicators) == 1:
        path_spec = path_spec_factory.Factory.NewPathSpec(
            type_indicators[0], parent=path_spec)

      if not type_indicators:
        # The RAW storage media image type cannot be detected based on
        # a signature so we try to detect it based on common file naming
        # schemas.
        file_system = resolver.Resolver.OpenFileSystem(path_spec)
        raw_path_spec = path_spec_factory.Factory.NewPathSpec(
            definitions.TYPE_INDICATOR_RAW, parent=path_spec)

        glob_results = raw.RawGlobPathSpec(file_system, raw_path_spec)
        if glob_results:
          path_spec = raw_path_spec

      # In case we did not find a storage media image type we keep looking
      # since not all RAW storage media image naming schemas are known and
      # its type can only detected by its content.
```

* adds a reminder to implement handling volume systems.

```
      # TODO: determine which volume should be processed.

      # In case we did not find a volume system type we keep looking
      # since we could be dealing with a store media image that contains
      # a single volume.
```

Note that the dfVFS analyzer can return more than one type indicator. The idea behind this is that the analyzer returns which back-ends support the format, and that based on the returned type indicators the most optimal back-end can be selected on a per case basis. For the sake of this example we bail out if more than one type indicator is returned by the analyzer.

* uses the dfVFS format analyzer to look for supported file systems;

```
      type_indicators = analyzer.Analyzer.GetFileSystemTypeIndicators(
          path_spec)

      if len(type_indicators) > 1:
        raise RuntimeError((
            u'Unsupported source: {0:s} found more than one file system '
            u'types.').format(source_path))

      if not type_indicators:
        logging.warning((
            u'Unable to find a supported file system, calculating digest hash '
            u'of file: {0:s} instead.').format(source_path)
        path_spec = path_spec_factory.Factory.NewPathSpec(
            definitions.TYPE_INDICATOR_OS, location=source_path)

      elif type_indicators[0] != definitions.TYPE_INDICATOR_TSK:
        raise RuntimeError((
            u'Unsupported source: {0:s} found unsupported file system '
            u'type: {1:s}.').format(source_path, type_indicators[0]))

      else:
        path_spec = path_spec_factory.Factory.NewPathSpec(
            definitions.TYPE_INDICATOR_TSK, location=u'/',
            parent=path_spec)
```

### Handling volume systems
Handling volume systems can be complex since we have to deal with various scenarios:

* a volume systems can contained within another volume system, e.g. a Volume Shadow Snapshot (VSS) volume within an MBR partitioned hard disk;
* a volume (system) can be encrypted, e.g. BitLocker (BDE);
* a volume system can be made up out of multiple other volumes, e.g. an Linux LVM spanning multiple MBR partitioned hard disks.

To find the upper level volume system we add several class methods to the RecursiveHasher class, namely:

* ``` _GetNextLevelTSKPartionVolumeSystemPathSpec; ``` which determines the next level from a SleuthKit supported partitioning (volume) system;
* ``` _GetNextLevelVshadowVolumeSystemPathSpec; ``` which determines the next level from a Volume Shadow Snapshot (VSS) volume system;
* ``` _GetUpperLevelVolumeSystemPathSpec; ``` which will determine the path specification of the upper level volume system.

Support for other volume systems might be added in the future, therefore we choose to bail out when dfVFS detects a volume system the recursive hasher script does not support.

In the ``` _GetUpperLevelVolumeSystemPathSpec ``` method the dfVFS format analyzer is used to look for supported volume systems.

Add a class method to determine the path specification of the upper level volume system.
```
  def _GetUpperLevelVolumeSystemPathSpec(self, source_path_spec):
    """Determines the upper level volume system path specification.

    Args:
      source_path_spec: the source path specification (instance of
                        dfvfs.PathSpec).

    Returns:
      The upper level volume system path specification (instance of
      dfvfs.PathSpec).

    Raises:
      RuntimeError: if the format of or within the source is not supported.
    """
    type_indicators = analyzer.Analyzer.GetVolumeSystemTypeIndicators(
        source_path_spec)

    if not type_indicators:
      # No supported volume system found, we are at the upper level.
      return source_path_spec

    if len(type_indicators) > 1:
      raise RuntimeError(
          u'Unsupported source found more than one volume system types.')

    if type_indicators[0] == definitions.TYPE_INDICATOR_TSK_PARTITION:
      path_spec = self._GetNextLevelTSKPartionVolumeSystemPathSpec(
          source_path_spec)

    elif type_indicators[0] == definitions.TYPE_INDICATOR_VSHADOW:
      path_spec = self._GetNextLevelVshadowVolumeSystemPathSpec(
          source_path_spec)

    else:
      raise RuntimeError((
          u'Unsupported source found unsupported volume system '
          u'type: {0:s}.').format(type_indicators[0]))

    return path_spec
```

In the ``` _GetNextLevelTSKPartionVolumeSystemPathSpec ``` method the dfVFS SleuthKit volume system is used to determine the available partitions. The function:

* raises an exception if no available partitions were found, because this means the SleuthKit found a supported partitioning system but it does not contain usable partitions and manual inspection might be required;
* returns a path specification if one available partition was found;
* ask the user to which partition should be processed if more than one available partition was found.

For the sake of the example we do not implement handling more than one partition.

Add the necessary import:
```
from dfvfs.volume import tsk_volume_system
```

Add class constants to define the human readable size units:
```
  # For context see: http://en.wikipedia.org/wiki/Byte
  _UNITS_1000 = [u'B', u'kB', u'MB', u'GB', u'TB', u'EB', u'ZB', u'YB']
  _UNITS_1024 = [u'B', u'KiB', u'MiB', u'GiB', u'TiB', u'EiB', u'ZiB', u'YiB']
```

Add a helper class method to print the volume sizes as a human readable size string.
```
  def _FormatHumanReadableSize(self, size):
    """Formats the size as a human readable string.

    Args:
      size: The size in bytes.

    Returns:
      A human readable string of the size.
    """
    magnitude_1000 = 0
    size_1000 = float(size)
    while size_1000 >= 1000:
      size_1000 /= 1000
      magnitude_1000 += 1

    magnitude_1024 = 0
    size_1024 = float(size)
    while size_1024 >= 1024:
      size_1024 /= 1024
      magnitude_1024 += 1

    size_string_1000 = None
    if magnitude_1000 > 0 and magnitude_1000 <= 7:
      size_string_1000 = u'{0:.1f}{1:s}'.format(
          size_1000, self._UNITS_1000[magnitude_1000])

    size_string_1024 = None
    if magnitude_1024 > 0 and magnitude_1024 <= 7:
      size_string_1024 = u'{0:.1f}{1:s}'.format(
          size_1024, self._UNITS_1024[magnitude_1024])

    if not size_string_1000 or not size_string_1024:
      return u'{0:d} B'.format(size)

    return u'{0:s} / {1:s} ({2:d} B)'.format(
        size_string_1024, size_string_1000, size)
```

Add a class method to determine the next level from a SleuthKit supported partitioning (volume) system.
```
  def _GetNextLevelTSKPartionVolumeSystemPathSpec(self, source_path_spec):
    """Determines the next level volume system path specification.

    Args:
      source_path_spec: the source path specification (instance of
                        dfvfs.PathSpec).

    Returns:
      The next level volume system path specification (instance of
      dfvfs.PathSpec).

    Raises:
      RuntimeError: if the format of or within the source is not supported.
    """
    volume_system_path_spec = path_spec_factory.Factory.NewPathSpec(
        definitions.TYPE_INDICATOR_TSK_PARTITION, location=u'/',
        parent=source_path_spec)

    volume_system = tsk_volume_system.TSKVolumeSystem()
    volume_system.Open(volume_system_path_spec)

    volume_identifiers = []
    for volume in volume_system.volumes:
      volume_identifier = getattr(volume, 'identifier', None)
      if volume_identifier:
        volume_identifiers.append(volume_identifier)

    if not volume_identifiers:
      logging.warning(u'No supported partitions found.')
      return source_path_spec

    if len(volume_identifiers) == 1:
      return path_spec_factory.Factory.NewPathSpec(
          definitions.TYPE_INDICATOR_TSK_PARTITION, location=u'/p1',
          parent=source_path_spec)

    print(u'The following partitions were found:')
    print(u'Identifier\tOffset\t\tSize')

    for volume_identifier in sorted(volume_identifiers):
      volume = volume_system.GetVolumeByIdentifier(volume_identifier)
      if not volume:
        raise RuntimeError(
            u'Volume missing for identifier: {0:s}.'.format(volume_identifier))

      volume_extent = volume.extents[0]
      print(
          u'{0:s}\t\t{1:d} (0x{1:08x})\t{2:s}'.format(
              volume.identifier, volume_extent.offset,
              self._FormatHumanReadableSize(volume_extent.size)))

    print(u'')

    while True:
      print(
          u'Please specify the identifier of the partition that should '
          u'be processed:')

      selected_volume_identifier = sys.stdin.readline()
      selected_volume_identifier = selected_volume_identifier.strip()

      if selected_volume_identifier in volume_identifiers:
        break

      print(u'')
      print(
          u'Unsupported partition identifier, please try again or abort '
          u'with Ctrl^C.')
      print(u'')

    location = u'/{0:s}'.format(selected_volume_identifier)

    return path_spec_factory.Factory.NewPathSpec(
        definitions.TYPE_INDICATOR_TSK_PARTITION, location=location,
        parent=source_path_spec)
```

*TODO implement this function*

Add a class method to determine the next level from a Volume Shadow Snapshot (VSS) volume system.

```
  def _GetNextLevelVshadowVolumeSystemPathSpec(self, source_path_spec):
    """Determines the next level volume system path specification.

    Args:
      source_path_spec: the source path specification (instance of
                        dfvfs.PathSpec).

    Returns:
      The next level volume system path specification (instance of
      dfvfs.PathSpec).

    Raises:
      RuntimeError: if the format of or within the source is not supported.
    """
    # TODO: implement.
    return source_path_spec
```

And finally we replace our reminder:
```
      # TODO: determine which volume should be processed.
```

by a call to ``` _GetUpperLevelVolumeSystemPathSpec ```:
```
      path_spec = self._GetUpperLevelVolumeSystemPathSpec(path_spec)
```

### The method to recursively calculate message digest hashes
To recursively calculate message digest hashes we add several class methods to the RecursiveHasher class, namely:

* ``` CalculateHashes; ``` which will take the base path specification and recursively calculate message digest hashes;
* ``` _CalculateHashesFileEntry; ``` which will take a dfVFS file entry object and recursively calculate message digest hashes;
* ``` _CalculateHashFileEntry; ``` which will take a dfVFS file entry object and calculates a MD5 (message digest) hash of the corresponding file data.

In the ``` CalculateHashes ``` method the dfVFS resolver is used to resolve a path specification into a file system and file entry object.

* The file system object is used in ``` _CalculateHashesFileEntry ``` method to join path segments to create a represent-able version of the operating system path or path within the image.
* The file entry object is used to recurs through the file entry hierarchy.

Add the necessary import:
```
from dfvfs.resolver import resolver
```

Add a class method to recursively calculate the message digest hashes given a base path specification.
```
  def CalculateHashes(self, base_path_spec, output_writer):
    """Recursive calculates hashes starting with the base path specification.

    Args:
      base_path_spec: the base path specification (instance of dfvfs.PathSpec).
      output_writer: the output writer (instance of StdoutWriter).
    """
    file_system = resolver.Resolver.OpenFileSystem(base_path_spec)
    file_entry = resolver.Resolver.OpenFileEntry(base_path_spec)
    if file_entry is None:
      logging.warning(
          u'Unable to open base path specification:\n{0:s}'.format(
              base_path_spec.comparable))
      return

    self._CalculateHashesFileEntry(file_system, file_entry, u'', output_writer)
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

In the ``` _CalculateHashFileEntry ``` method the file-like object is obtained from the file entry object by calling it's GetFileObject method. Note that the file-like is opened on return and that an explicit close of the file-like object removes it from the resolver cache (if used).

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

# Recursive file hashing - part 2
In this example we revisit the recursive file hashing script created in part 1 and implement support for the source scanner.

## Source scanner
The source scanner is a helper to detect different source types and the file systems that are contained within them.

First we remove the following imports:
```
from dfvfs.analyzer import analyzer
```

And add the following imports:
```
from dfvfs.helpers import source_scanner
```

Next we revisit the GetBasePathSpec method.

```
  def GetBasePathSpec(self, source_path):
    """Determines the base path specification.

    Args:
      source_path: the source path.

    Returns:
      The base path specification (instance of dfvfs.PathSpec).

    Raises:
      RuntimeError: if the source path does not exists, or if the source path
                    is not a file or directory, or if the format of or within
                    the source file is not supported.
    """
    if not os.path.exists(source_path):
      raise RuntimeError(u'No such source: {0:s}.'.format(source_path))

    scanner = source_scanner.SourceScanner()
    scan_context = source_scanner.SourceScannerContext()
    scan_path_spec = None

    scan_context.OpenSourcePath(source_path)

    while True:
      scanner.Scan(scan_context, scan_path_spec=scan_path_spec)

      # The source is a directory or file.
      if scan_context.source_type in [
          scan_context.SOURCE_TYPE_DIRECTORY, scan_context.SOURCE_TYPE_FILE]:
        break

      if not scan_context.last_scan_node:
        raise RuntimeError(
            u'No supported file system found in source: {0:s}.'.format(
                source_path))

      # The source scanner found a file system.
      if scan_context.last_scan_node.type_indicator in [
          definitions.TYPE_INDICATOR_TSK]:
        break

      # The source scanner found a BitLocker encrypted volume and we need
      # a credential to unlock the volume.
      if scan_context.last_scan_node.type_indicator in [
          definitions.TYPE_INDICATOR_BDE]:
        # TODO: ask for password.
        scan_path_spec = scan_context.last_scan_node.path_spec

      # The source scanner found a partition table and we need to know
      # which partition to process.
      elif scan_context.last_scan_node.type_indicator in [
          definitions.TYPE_INDICATOR_TSK_PARTITION]:
        scan_path_spec = self._GetNextLevelTSKPartionVolumeSystemPathSpec(
            scan_context)

      # The source scanner found Volume Shadow Snapshot and we need to know
      # which one to process.
      elif scan_context.last_scan_node.type_indicator in [
          definitions.TYPE_INDICATOR_VSHADOW]:
        scan_path_spec = self._GetNextLevelVshadowVolumeSystemPathSpec(
            scan_context)

      else:
        raise RuntimeError(
            u'Unsupported volume system found in source: {0:s}.'.format(
                source_path))

    return scan_context.last_scan_node.path_spec
```

The ``` _GetNextLevelTSKPartionVolumeSystemPathSpec ``` method is re-implemented as:

```
  def _GetNextLevelTSKPartionVolumeSystemPathSpec(self, scan_context):
    """Determines the next level volume system path specification.

    Args:
      scan_context: the scan context (instance of source_scanner.ScanContext).

    Returns:
      The next level volume system path specification (instance of
      dfvfs.PathSpec) or None.

    Raises:
      RuntimeError: if the scan context is invalid.
    """
    if (not scan_context or not scan_context.last_scan_node or
        not scan_context.last_scan_node.path_spec):
      raise RuntimeError(u'Invalid scan context.')

    volume_system = tsk_volume_system.TSKVolumeSystem()
    volume_system.Open(scan_context.last_scan_node.path_spec)

    volume_identifiers = []
    for volume in volume_system.volumes:
      volume_identifier = getattr(volume, 'identifier', None)
      if volume_identifier:
        volume_identifiers.append(volume_identifier)

    if not volume_identifiers:
      logging.warning(u'No supported partitions found.')
      return

    if len(volume_identifiers) == 1:
      selected_volume_identifier = u'p1'

    else:
      print(u'The following partitions were found:')
      print(u'Identifier\tOffset\t\tSize')

      for volume_identifier in volume_identifiers:
        volume = volume_system.GetVolumeByIdentifier(volume_identifier)
        if not volume:
          raise RuntimeError(
              u'Volume missing for identifier: {0:s}.'.format(
                  volume_identifier))

        volume_extent = volume.extents[0]
        print(
            u'{0:s}\t\t{1:d} (0x{1:08x})\t{2:s}'.format(
                volume.identifier, volume_extent.offset,
                self._FormatHumanReadableSize(volume_extent.size)))

      print(u'')

      while True:
        print(
            u'Please specify the identifier of the partition that should '
            u'be processed:')

        selected_volume_identifier = sys.stdin.readline()
        selected_volume_identifier = selected_volume_identifier.strip()

        if selected_volume_identifier in volume_identifiers:
          break

        print(u'')
        print(
            u'Unsupported partition identifier, please try again or abort '
            u'with Ctrl^C.')
        print(u'')

    # We need to return the path specification as defined by the scan node.
    selected_location = u'/{0:s}'.format(selected_volume_identifier)
    for scan_sub_node in scan_context.last_scan_node.sub_nodes:
      location = getattr(scan_sub_node.path_spec, 'location', u'')
      if location == selected_location:
        return scan_sub_node.path_spec
```

**TODO**

And finally we revisit the CalculateHashes method to handle more than one base path specification.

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
``` Factory.NewPathSpec ``` in path_spec/factory.py returns:
```
ValueError: Unused keyword arguments.
```

PathSpec does not allow you to pass unused keyword argument. If you get this error that means PathSpec detected one or more unsupported (or unused) keyword arguments. Also see: [Path specifications](https://github.com/log2timeline/dfvfs/wiki/Path-specifications).

# More information
Other code that implements dfVFS that can be used as an example:

* [winevt-kb: extract.py](https://github.com/libyal/winevt-kb/blob/master/extract.py)
* [winreg-kb](https://github.com/libyal/winreg-kb)