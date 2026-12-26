archive-tool check
==================

Synopsis
~~~~~~~~

*archive-tool check* [--prefix <prefix>] [--ignore-mtime] [--present]
[--stdin] <archive> [<file> ...]

Description
~~~~~~~~~~~

.. program:: archive-tool check

Check if files are in the archive.  For an archive and one or more
file paths, list the files that are not in the archive.  A file is
reported as not in the archive if it is either not present at all or
if its content or file system metadata does not match the entry in the
archive.  If the file is a directory and present in the archive, its
content is recursivly checked as well.

Options
~~~~~~~

.. program:: archive-tool check

.. option:: --prefix <prefix>

    Prefix for the path in the archive of files to be checked.

.. option:: --ignore-mtime

    Ignore the file modification time when checking whether a file is
    in the archive.

.. option:: --present

    Show files present in the archive, rather then missing ones.

.. option:: --stdin

    Read files to be checked from stdin, rather then from the command
    line.

.. option:: <archive>

    Path to the archive file.

.. option:: <file>

    Paths to files to be checked.
