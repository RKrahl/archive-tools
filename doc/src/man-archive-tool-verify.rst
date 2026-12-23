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

Return an exit code of 3 if any integrity issue was detected, return
an exit code of 0, indicating success if the archive passes all
integrity tests.

Options
~~~~~~~

.. program:: archive-tool verify

.. option:: <archive>

    Path to the archive file to verify.
