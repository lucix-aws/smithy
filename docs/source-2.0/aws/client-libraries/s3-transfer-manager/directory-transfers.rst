.. _aws-client-libraries-s3-transfer-manager-directory-transfers:

===================
Directory transfers
===================

Directory transfers move many objects with one operation. The upload directory
operation uploads the files in a local directory to a bucket. The download
directory operation downloads the objects that share a key prefix to a local
directory. Each file or object is transferred with the single object operations
described in :ref:`aws-client-libraries-s3-transfer-manager-upload` and
:ref:`aws-client-libraries-s3-transfer-manager-download`.


--------------
Failure policy
--------------

A failure policy is a callback that lets the caller control what happens when
the transfer of an individual file or object fails. The transfer manager invokes
it once for each failed transfer. The callback has access to:

* The directory transfer request.
* The individual upload or download request that failed.
* The error.

This specification does not dictate how the callback is defined. The transfer
manager MUST provide two predefined policies and MUST let callers supply their
own implementation, for example to record failed requests or to retry them.

* The default policy cancels all ongoing requests, terminates the directory
  transfer, and returns an error.
* The ignore policy ignores the failure and continues to transfer the other
  files or objects.

A transfer manager MAY provide a way to retry a failed transfer. The mechanism,
such as additional callback parameters, callback return values, or statically
available functions, is up to the language and runtime.


----------------
Upload directory
----------------

Request
-------

.. list-table::
    :header-rows: 1
    :widths: 22 48 10 10 10

    * - Member
      - Description
      - Type
      - Required
      - Default
    * - ``bucket``
      - The name of the bucket to upload objects to.
      - string
      - Yes
      -
    * - ``source``
      - The local directory to upload.
      - file path
      - Yes
      -
    * - ``followSymbolicLinks``
      - Whether to follow symbolic links when traversing the file tree.
      - boolean
      - No
      - ``false``
    * - ``recursive``
      - Whether to upload subdirectories recursively. A transfer manager MAY
        expose a numeric ``maxDepth`` instead, which sets the maximum depth of
        the traversal, if that is more idiomatic in the language.
      - boolean
      - No
      - ``false``
    * - ``s3Prefix``
      - The key prefix to use for each object. When it is not set, files are
        uploaded to the root of the bucket.
      - string
      - No
      - null
    * - ``filter``
      - A callback invoked for each file to exclude unwanted files. For example,
        a predicate that takes a file and returns whether to upload it.
      - language dependent
      - No
      - null
    * - ``uploadObjectRequestModifier``
      - A callback that lets the caller modify each individual upload request
        that the transfer manager generates. The transfer manager SHOULD create
        a modified copy and SHOULD NOT alter the original object or data
        structure.
      - language dependent
      - No
      - no-op
    * - ``failurePolicy``
      - The policy that handles failed uploads.
      - language dependent
      - No
      - Terminate the request on a failure.
    * - ``maxConcurrency``
      - The maximum number of concurrent uploads.
      - integer
      - No
      - 100

Response
--------

.. list-table::
    :header-rows: 1
    :widths: 25 55 10 10

    * - Member
      - Description
      - Type
      - Required
    * - ``objectsUploaded``
      - The number of objects that were uploaded.
      - integer
      - Yes
    * - ``objectsFailed``
      - The number of objects that failed to upload.
      - integer
      - Yes

Workflow
--------

.. image:: ./upload-multi-objects.png
    :width: 734
    :alt: A sequence diagram of an upload directory operation with the default
        failure policy. The caller invokes the upload directory operation and
        the transfer manager returns immediately. In a loop over the files, the
        transfer manager determines the object key from the relative path and
        uploads the object. The interactions with AWS S3 are the same as for
        a single object upload. When a request succeeds, the transfer manager
        completes that request. When a request fails, the transfer manager
        breaks the loop, cancels the other requests, and returns an exception
        to the caller. After the loop, the transfer manager returns the
        response.

The operation proceeds as follows:

1. Validate the source directory and return immediately to the caller.
2. For each file found while traversing the source directory, determine the
   object key from the relative path of the file and ``s3Prefix``.
3. Upload the file with the single object upload operation.
4. If the upload succeeds, complete the request for that file.
5. If the upload fails, apply the failure policy. With the default policy, stop
   the iteration, cancel the other uploads, and return an error to the caller.
6. When all files are processed, return the response with the number of
   uploaded and failed objects.


Behavior
--------

Validate the source directory
    The transfer manager MUST validate, when the operation is called, that the
    source exists and is a directory. If it does not exist or is not a
    directory, the transfer manager MUST return an error.

Traverse the directory
    The transfer manager MUST use the secure file APIs of the language or
    runtime to traverse the source, according to ``recursive`` or ``maxDepth``
    and ``followSymbolicLinks``.

    When following symbolic links, the transfer manager MUST handle circular
    links. If the file APIs of the language do not detect cycles, the transfer
    manager SHOULD track the directories it has visited and detect a cycle that
    way. If it detects a cycle, it SHOULD return an error.

    The transfer manager SHOULD upload files while it traverses the directory.
    It MUST skip empty directories.

    If traversal fails at any point, including in a subdirectory, the transfer
    manager MUST fail the request and return an error regardless of the failure
    policy. This happens, for example, when a directory is deleted during
    traversal or when the application has no permission on the directory.

Derive the object key
    The transfer manager MUST derive the key of each file from the local file
    name and ``s3Prefix``. The transfer manager MUST NOT add other validation on
    the derived key, such as a length check. The steps are:

    1. Take the path of the file relative to the source directory. The path MUST
       NOT start with ``/``.
    2. If the file separator of the system is not ``/``, replace it with ``/`` in
       the relative path.
    3. Append ``/`` to ``s3Prefix``. Skip this step if ``s3Prefix`` is empty or
       already ends with ``/``.
    4. Prepend ``s3Prefix`` to the string from step 2.

    For example, with an ``s3Prefix`` of ``photos`` and the relative path
    ``2025/Jan/1.jpg``, the object key is ``photos/2025/Jan/1.jpg``.

    :ref:`aws-client-libraries-s3-transfer-manager-directory-upload-example`
    shows the keys derived for a complete directory tree.

Limit concurrency
    The transfer manager SHOULD limit the number of concurrent file uploads for
    each upload directory request to ``maxConcurrency``.


------------------
Download directory
------------------

Request
-------

.. list-table::
    :header-rows: 1
    :widths: 22 48 10 10 10

    * - Member
      - Description
      - Type
      - Required
      - Default
    * - ``bucket``
      - The name of the bucket.
      - string
      - Yes
      -
    * - ``destination``
      - The local destination directory.
      - file path
      - Yes
      -
    * - ``s3Prefix``
      - Limits the objects to download to the keys that begin with the prefix.
      - string
      - No
      - null
    * - ``filter``
      - A callback invoked for each object to exclude unwanted objects. For
        example, a predicate that takes an S3 object and returns whether to
        download it.
      - language dependent
      - No
      - null
    * - ``downloadObjectRequestModifier``
      - A callback that lets the caller modify each individual download request
        that the transfer manager generates. The transfer manager SHOULD create
        a modified copy and SHOULD NOT alter the original object or data
        structure.
      - language dependent
      - No
      - no-op
    * - ``failurePolicy``
      - The policy that handles failed downloads.
      - language dependent
      - No
      - Terminate the request on a failure.
    * - ``maxConcurrency``
      - The maximum number of concurrent downloads.
      - integer
      - No
      - 100

Response
--------

.. list-table::
    :header-rows: 1
    :widths: 25 55 10 10

    * - Member
      - Description
      - Type
      - Required
    * - ``objectsDownloaded``
      - The number of objects that were downloaded.
      - integer
      - Yes
    * - ``objectsFailed``
      - The number of objects that failed to download.
      - integer
      - Yes

Workflow
--------

.. image:: ./download-multi-objects.png
    :width: 833
    :alt: A sequence diagram of a download directory operation with the default
        failure policy. The caller invokes the download directory operation and
        the transfer manager returns immediately. In an outer loop over the
        pages of the ListObjectsV2 response, the transfer manager sends a
        ListObjectsV2 request and receives the response. In an inner loop over
        the objects in the page, it determines the local target path from the
        key, downloads the object, and writes the file. The interactions with
        AWS S3 are the same as for a single object download. When a request
        succeeds, the transfer manager completes that request. When a request
        fails, the transfer manager breaks the loop, cancels the ongoing
        request, and returns an exception to the caller. At the end of each page
        the transfer manager checks whether the response has a next page. After
        the last page, the transfer manager returns the response.

The operation proceeds as follows:

1. Validate the destination directory and return immediately to the caller.
2. Send a ``ListObjectsV2`` request with ``s3Prefix`` and a null delimiter.
3. For each object in the page, determine the local path from the object key.
4. Download the object with the single object download operation and write the
   file.
5. If the download succeeds, complete the request for that object.
6. If the download fails, apply the failure policy. With the default policy,
   stop the iteration, cancel the ongoing downloads, and return an error to the
   caller.
7. When all objects of the page are processed, check whether the response has a
   next page. If it does, send the next ``ListObjectsV2`` request and go to
   step 3.
8. When there are no more pages, return the response with the number of
   downloaded and failed objects.


Behavior
--------

Validate the destination directory
    * If the destination exists, the transfer manager MUST validate that it is a
      directory and MUST return an error if it is not.
    * If the destination does not exist, the transfer manager MUST create it and
      all of its parent directories. The transfer manager MUST use the default
      file creation permissions of the language or runtime when it creates files
      and directories.

List the objects
    The transfer manager MUST call ``ListObjectsV2`` with ``s3Prefix`` as the
    prefix, and MUST use a null delimiter. A ``/`` delimiter would split the
    results by directory level and increase the number of requests. The
    transfer manager MUST handle pagination. It SHOULD download objects while it
    iterates the listing, so that it does not load the metadata of all objects
    into memory at once.

Derive the local path
    The transfer manager MUST derive the relative local path from the object key
    and the file separator of the system:

    1. If the file separator of the system is not ``/``, replace each ``/`` in
       the key with the file separator. For example, on Windows the key
       ``notes/2021/1.txt`` becomes ``notes\2021\1.txt``.
    2. Combine the destination directory with the result of step 1 to create the
       full local path. Validate that the path contains no path traversal
       sequences, such as ``../`` or ``..\``, that would escape the destination
       directory. If the transfer manager detects path traversal, or the path
       is invalid for the local file system, it MUST handle the object according
       to the failure policy and return a clear error message.

    :ref:`aws-client-libraries-s3-transfer-manager-directory-download-example`
    shows the local paths derived for a complete set of keys.

Skip folder objects
    The transfer manager MUST skip objects whose key ends in ``/`` and whose size
    is zero. The AWS S3 console creates these objects to represent folders,
    and they are not downloaded as files.

Handle case conflicts
    On a case-insensitive file system, such as the default file system on
    Windows, the transfer manager SHOULD detect conflicts between object keys
    that differ only by case, if the language or runtime provides file system
    APIs that report case sensitivity. For example, a bucket that contains both
    ``foobar`` and ``FOOBAR`` would cause a file overwrite on a case-insensitive
    file system. The transfer manager MUST handle a detected conflict according
    to the failure policy.

    The transfer manager MUST include tests that verify cross-platform behavior
    on Linux, Windows, and macOS file systems.

Limit concurrency
    The transfer manager SHOULD limit the number of concurrent downloads for
    each download directory request to ``maxConcurrency``.


.. _aws-client-libraries-s3-transfer-manager-directory-upload-example:

-------------------------------------
Example: mapping files to object keys
-------------------------------------

Given a request to upload the local directory ``/test`` to a bucket, without
``s3Prefix``, where ``/test`` has this layout:

.. code-block:: text

    test
    |- sample.jpg
    |- photos
       |- 2022
          |- January
          |  |- sample.jpg
          |- February
             |- sample1.jpg
             |- sample2.jpg
             |- sample3.jpg

The bucket contains these objects after the upload. The name of the source
directory is not part of the keys, because the keys derive from the path
relative to the source directory.

.. list-table::
    :header-rows: 1
    :widths: 50 50

    * - Local file
      - Object key
    * - ``/test/sample.jpg``
      - ``sample.jpg``
    * - ``/test/photos/2022/January/sample.jpg``
      - ``photos/2022/January/sample.jpg``
    * - ``/test/photos/2022/February/sample1.jpg``
      - ``photos/2022/February/sample1.jpg``
    * - ``/test/photos/2022/February/sample2.jpg``
      - ``photos/2022/February/sample2.jpg``
    * - ``/test/photos/2022/February/sample3.jpg``
      - ``photos/2022/February/sample3.jpg``


.. _aws-client-libraries-s3-transfer-manager-directory-download-example:

-------------------------------------------
Example: mapping object keys to local files
-------------------------------------------

Given a bucket that contains these keys:

.. code-block:: text

    sample.jpg
    photos/2022/January/sample.jpg
    photos/2022/February/sample1.jpg
    photos/2022/February/sample2.jpg
    photos/2022/February/sample3.jpg

A request to download the bucket to the destination ``/test``, without
``s3Prefix``, creates these files:

.. list-table::
    :header-rows: 1
    :widths: 50 50

    * - Object key
      - Local file
    * - ``sample.jpg``
      - ``/test/sample.jpg``
    * - ``photos/2022/January/sample.jpg``
      - ``/test/photos/2022/January/sample.jpg``
    * - ``photos/2022/February/sample1.jpg``
      - ``/test/photos/2022/February/sample1.jpg``
    * - ``photos/2022/February/sample2.jpg``
      - ``/test/photos/2022/February/sample2.jpg``
    * - ``photos/2022/February/sample3.jpg``
      - ``/test/photos/2022/February/sample3.jpg``

The resulting directory has this layout:

.. code-block:: text

    test
    |- sample.jpg
    |- photos
       |- 2022
          |- January
          |  |- sample.jpg
          |- February
             |- sample1.jpg
             |- sample2.jpg
             |- sample3.jpg
