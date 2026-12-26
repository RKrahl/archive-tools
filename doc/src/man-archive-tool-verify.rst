archive-tool verify
===================

Synopsis
~~~~~~~~

*archive-tool verify* <archive>

Description
~~~~~~~~~~~

.. program:: archive-tool verify

Verify the integrity of an archive.  For all entries in the manifest,
check that the corresponding object is in the archive and that file
stats and checksums match.

Options
~~~~~~~

.. program:: archive-tool verify

.. option:: <archive>

    Path to the archive file to verify.

Exit Status
~~~~~~~~~~~

The command returns the following exit value:

3
    if any integrity issue was detected,

0
    if the archive passes all integrity tests.
