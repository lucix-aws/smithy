.. _aws-client-libraries-s3-transfer-manager-progress:

==================
Progress listeners
==================

A progress listener receives event-driven updates about a transfer throughout
the lifecycle of a request. A transfer manager MUST let callers provide a list
of progress listeners at the client level and at the request level.

A progress listener supports the following callbacks. All callbacks are
read-only.

``transferInitiated``
    A new transfer was initiated. The transfer manager invokes this callback
    exactly once per transfer, right after the operation starts. The callback
    gives access to the transfer request (the upload request for an upload, the
    download request for a download) and to a progress snapshot.

``bytesTransferred``
    Additional bytes were submitted or received. The transfer manager can invoke
    this callback many times per transfer, depending on the size of the transfer
    and the size of the I/O buffers. It MUST invoke the callback at least once
    for a successful transfer. The callback gives access to the transfer request
    and to a progress snapshot.

``transferComplete``
    The transfer completed successfully. The transfer manager invokes this
    callback exactly once for a successful transfer. The callback gives access
    to the transfer request and to a progress snapshot.

``transferFailed``
    The transfer failed. The transfer manager invokes this callback exactly once
    for a failed transfer. The callback gives access to the transfer request and
    to a progress snapshot.


-------------------------------------
Progress snapshot for a single object
-------------------------------------

.. list-table::
    :header-rows: 1
    :widths: 20 45 10 25

    * - Member
      - Description
      - Required
      - Notes
    * - ``transferredBytes``
      - The total number of bytes transferred so far.
      - Yes
      -
    * - ``totalBytes``
      - The total size of the transfer.
      - No
      - For an upload, the value is known before the transfer starts. For a
        download, the value is unknown until the ``GetObject`` response is
        received.
    * - ``response``
      - The transfer response. For a download, this is the download response,
        and it is known before streaming starts. For an upload, this is the
        upload response, and it is not known until streaming finishes.
      - No
      -


------------------------------------------
Progress snapshot for a directory transfer
------------------------------------------

.. list-table::
    :header-rows: 1
    :widths: 25 60 15

    * - Member
      - Description
      - Required
    * - ``transferredBytes``
      - The total number of bytes transferred so far.
      - Yes
    * - ``totalBytes``
      - The total size of all objects.
      - No
    * - ``transferredFiles``
      - The total number of files transferred so far.
      - Yes
    * - ``totalFiles``
      - The total number of files.
      - No
