archive-tool diff
=================

Synopsis
~~~~~~~~

*archive-tool diff* [--report-meta] [--skip-dir-content] <archive1> <archive2>

Description
~~~~~~~~~~~

.. program:: archive-tool diff

Show the differences between two archives.  List all entries that are
only present in one of the archives, but not in the other or whose
entry in the respective archive does not match: different type,
different target for symbolic links, or different content for regular
files.  Differences in file system metadata are only considered if the
`--report-meta` option was given in the command line.

Options
~~~~~~~

.. program:: archive-tool diff

.. option:: --report-meta

    Also show differences in file system metadata.

.. option:: --skip-dir-content

    In the case of a subdirectory missing from one archive, only
    report the directory, but skip its content.

.. option:: <archive1>

    Path to the first archive file to compare.

.. option:: <archive2>

    Path to the second archive file to compare.

Exit Status
~~~~~~~~~~~

The command returns the following exit value:

0
    if no differences between the archives are found,

100
    if differences in file system meta was found for one or entry in
    the archives,

101
    if differences in the content for any regular file or a different
    target for any symbolic link was found,

102
    if any entry in the respective archive had a different type or if
    any entry was missing in one of the archives,

If more than one difference was reported, the largest of the relevant
values is returned.
