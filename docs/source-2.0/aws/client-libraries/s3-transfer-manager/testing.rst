.. _aws-client-libraries-s3-transfer-manager-testing:

====================
Testing requirements
====================

The test plan of a transfer manager MUST include AWS S3 Express One Zone
(directory buckets), in addition to general purpose buckets. This surfaces
differences in behavior between the two bucket types early, so that the
differences are addressed in the service instead of through client-side
workarounds.

----------------
Functional tests
----------------

The behavior in the other pages of this specification is checked by six test
case suites. Each suite is a list of cases, and each case has the same parts:

* A summary of what the case checks.
* The configuration of the transfer manager under test, such as the target part
  size, the multipart upload threshold, the checksum options, and the maximum
  concurrency.
* The transfer request, such as the bucket, the key or prefix, and the content
  length or the layout of the local file tree.
* The ordered list of AWS S3 requests that the transfer manager is expected
  to send, each with the response that a test double returns for it. The
  expected requests include the operation, the part number or range, the
  checksum members, and the ``If-Match`` header where it applies.
* The expected outcome, which is either a successful result with counts and
  sizes or an error with an error code and message.

Unless a case says otherwise, the upload suites use a target part size of 8 MiB,
a multipart upload threshold of 16 MiB, and ``requestChecksumCalculation`` set
to ``WHEN_SUPPORTED``. The download suites use a target part size of 8 MiB and
``responseChecksumValidation`` set to ``WHEN_SUPPORTED``. The directory suites
use a maximum concurrency of 10.

Single object upload
--------------------

This suite has ten cases. Except for the last case, the upload request asks for
the ``CRC32`` checksum algorithm.

* A 10 MiB object, which is below the threshold, is uploaded with one
  ``PutObject`` request that carries the full content length.
* A 24 MiB object is uploaded with a multipart upload. The transfer manager
  sends ``CreateMultipartUpload`` with the ``CRC32`` algorithm, three
  ``UploadPart`` requests of 8 MiB with part numbers 1 to 3, and
  ``CompleteMultipartUpload`` that lists the ETag and checksum of each part and
  sets ``MpuObjectSize`` to 25,165,824.
* A multipart upload whose final part is smaller than the part size. The case
  asserts that part 1 is 8 MiB, part 2 is 2 MiB, and ``MpuObjectSize`` is the
  total of 10 MiB.
* A 16 MiB object, which equals the threshold and is therefore uploaded with a
  multipart upload, where the caller provides a ``CRC32`` full object checksum.
  The case asserts that ``CreateMultipartUpload`` and ``CompleteMultipartUpload``
  carry the checksum type ``FULL_OBJECT``, and that ``CompleteMultipartUpload``
  carries the checksum value the caller provided.
* A single object upload with checksum calculation. The case asserts that the
  ``PutObject`` request names the ``CRC32`` algorithm.
* A failed part. Part 1 succeeds and part 2 returns a 500 response. The case
  asserts that the transfer manager sends ``AbortMultipartUpload`` and returns
  the error.
* A failed ``CompleteMultipartUpload``. Both parts succeed and the completion
  returns a 500 response. The case asserts that the transfer manager sends
  ``AbortMultipartUpload`` and returns the error.
* A part count mismatch. A 24 MiB object needs three parts, but the source
  provides only one. The case asserts a validation error that states that three
  parts were expected and one was received, and that the transfer manager sends
  ``AbortMultipartUpload``.
* A part size mismatch. For a 16 MiB object, part 1 contains 4 MiB instead of 8
  MiB. The case asserts a validation error that names the expected and actual
  sizes, and that the transfer manager sends ``AbortMultipartUpload``.
* A 5 MiB file uploaded from a path to an S3 Express One Zone directory bucket
  with one ``PutObject`` request.

Single object download
----------------------

This suite has thirteen cases. Except for the last case, the download request
sets ``ChecksumMode`` to ``ENABLED``, and the later requests of a multipart download
carry an ``If-Match`` header with the ETag of the first response.

* Part GET of a 1 MiB object. The transfer manager sends one request with part
  number 1, and the response reports one part.
* Part GET of a 24 MiB object. The transfer manager sends part 1, then parts 2
  and 3 with ``If-Match``.
* Part GET of an object whose non-final parts have unequal sizes (6 MiB, 5 MiB,
  and 1 MiB). The case asserts that the parts are written at offsets 0,
  6,291,456, and 11,534,336, derived from the actual sizes of the preceding
  parts, and that the reassembled object equals the source byte for byte.
* Ranged GET of a 1 MiB object. The transfer manager sends one request with
  ``Range: bytes=0-8388607`` and the response contains the whole object.
* Ranged GET of a 24 MiB object. The transfer manager sends the ranges
  ``bytes=0-8388607``, ``bytes=8388608-16777215``, and
  ``bytes=16777216-25165823``, and the last two carry ``If-Match``.
* Part GET where the request for part 2 returns a 500 response. The case asserts
  that the download fails with the error.
* Ranged GET where the request for the second range returns a 500 response. The
  case asserts that the download fails with the error.
* Part GET of an 8 MiB object with checksum validation. The case asserts that
  the checksum in the response matches and that the download succeeds.
* Part GET where the checksum in the response does not match the received data.
  The case asserts a checksum mismatch error.
* Part GET of a 10 MiB object whose last part is smaller. The case asserts two
  parts, the second of 2 MiB.
* Ranged GET of the same 10 MiB object, with two ranges.
* Part GET where the response reports three parts but the transfer manager
  receives only two. The case asserts a validation error that states that three
  parts were expected and two were received.
* A 5 MiB object downloaded to a file path from an S3 Express One Zone
  directory bucket.

Upload directory
----------------

This suite has ten cases.

* A recursive upload of three files, two in ``2023/jan`` and one at the top
  level. The keys equal the relative paths, and the response reports three
  uploaded objects and no failed objects.
* The same layout with ``s3Prefix`` set to ``backup``. Every key starts with
  ``backup/``.
* A non-recursive upload. Only the top-level file is uploaded, and the file in
  the subdirectory is skipped.
* An upload with a filter that accepts ``*.jpg``. The ``.jpg`` file is uploaded
  and the ``.txt`` file is not.
* A failure policy that continues. One file uploads and the other fails with a
  403 ``AccessDenied`` response. The case asserts one uploaded object and one
  failed object.
* The default failure policy. The first upload fails with a 403 ``AccessDenied``
  response. The case asserts that the operation stops and returns the error,
  with zero uploaded objects and one failed object.
* A source directory that does not exist. The case asserts an error that states
  that the directory was not found, and that no request is sent to AWS S3.
* An empty source directory. The case asserts success with zero uploaded and
  zero failed objects, and no request.
* An upload to an S3 Express One Zone directory bucket of a file at the top level
  and a file in a subdirectory. The keys are ``report.pdf`` and
  ``data/metrics.csv``.
* A non-recursive upload of a 20 MiB file and a 2 KiB file. The large file uses
  a multipart upload, the small file uses ``PutObject``, and both are counted as
  uploaded.

Upload directory, cross-platform
--------------------------------

This suite has four cases that check the derivation of object keys on different
operating systems.

* Windows. The source is ``C:\Users\user\Documents`` with ``s3Prefix`` set to
  ``backup``. The case asserts that backslashes in the relative paths become
  forward slashes, so a file in ``projects`` has the key
  ``backup/projects/presentation.pptx``.
* macOS. The source is ``/Users/user/Pictures`` with ``s3Prefix`` set to
  ``photos``. The forward slashes are preserved.
* Linux. The source is ``/home/user/workspace/project`` with ``s3Prefix`` set to
  ``code``. The forward slashes are preserved.
* Linux case sensitivity. The files ``readme.txt`` and ``README.TXT`` are
  distinct, and both are uploaded under the keys ``backup/readme.txt`` and
  ``backup/README.TXT``.

Download directory
------------------

This suite has ten cases. Every case asserts that the transfer manager sends
``ListObjectsV2`` with a null delimiter.

* A basic download of three objects at the top level of a bucket, written to the
  destination directory, with three downloaded objects and none failed.
* A download with ``s3Prefix`` set to ``photos/``. The ``ListObjectsV2`` request
  carries the prefix, and the objects are written to local paths that keep the
  full key relative to the destination.
* A download with a filter that accepts ``*.jpg``. Only the ``.jpg`` object is
  requested.
* Folder objects. The keys ``data/folder1/`` and ``data/folder2/`` have zero
  size and end in ``/``. The case asserts that they are skipped and only
  ``data/file1.txt`` is downloaded.
* Path traversal with the key ``../../../etc/passwd`` and a failure policy that
  continues. The case asserts that the object is rejected and counted as failed,
  that ``safe-file.txt`` is downloaded, and that nothing is written outside the
  destination.
* Path traversal with the key ``../2023/Jan/1.png``, with the same assertions.
* Path traversal with the key ``foo/../2023/../../Jan/1.png``, where the path
  contains several levels and resolves outside the destination, with the same
  assertions.
* A failure policy that continues. The first object returns a 404 ``NoSuchKey``
  response and the second downloads. The case asserts one downloaded and one
  failed object.
* The default failure policy. The first object returns a 404 ``NoSuchKey``
  response. The case asserts that the operation stops, that no file is written,
  and that the response counts zero downloaded and one failed object.
* A download from an S3 Express One Zone directory bucket of the keys
  ``report.pdf`` and ``data/metrics.csv``.

Download directory, cross-platform
----------------------------------

This suite has nine cases that check the derivation of local paths and the
handling of file system differences.

* Windows. The destination is ``C:\Downloads`` and ``s3Prefix`` is
  ``documents/``. The case asserts that forward slashes in the keys become
  backslashes, so the key ``documents/data/spreadsheet.xlsx`` is written to
  ``C:\Downloads\documents\data\spreadsheet.xlsx``.
* macOS. The destination is ``/Users/user/Downloads`` and ``s3Prefix`` is
  ``photos/``. The keys map to paths under ``photos``.
* Linux. The destination is ``/home/user/downloads`` and ``s3Prefix`` is
  ``projects/``. The keys map to paths under ``projects``.
* Windows case conflict with a failure policy that continues. The keys
  ``readme.txt`` and ``README.TXT`` name the same file. The case asserts that the
  conflict is detected, one object is downloaded, and one is counted as failed.
* Windows case conflict with the default failure policy. The keys
  ``document.pdf`` and ``DOCUMENT.PDF`` conflict. The case asserts that the
  operation stops with a case conflict error, and that the response counts zero
  downloaded and two failed objects.
* Windows invalid file names. The keys ``file<with>invalid:chars?.txt`` and
  ``another|invalid*file.txt`` contain characters that Windows does not allow,
  and the failure policy continues. The case asserts that ``valid-file.txt`` is
  downloaded, that the two other objects fail with an invalid file name error
  that lists the offending characters, and that the response counts one
  downloaded and two failed objects.
* Linux case sensitivity. The keys ``readme.txt`` and ``README.TXT`` are distinct
  files, and both are downloaded.
* macOS case conflict with a failure policy that continues. The keys
  ``report.pdf`` and ``REPORT.PDF`` conflict. The case asserts one downloaded and
  one failed object.
* Linux special characters. The keys ``file:with*special<chars>.txt`` and
  ``another|file?.txt`` are valid on Linux, and the case asserts that both are
  downloaded.


-----------------
Performance tests
-----------------

A transfer manager MUST run performance tests before it is released. The tests
MUST measure latency, memory usage, and CPU usage for each test case.

Single object operations
------------------------

.. list-table::
    :header-rows: 1
    :widths: 20 40 20 20

    * - Operation
      - Test case
      - Object size
      - Instance type
    * - Download file
      - Write to tmpfs
      - 1 byte
      - General purpose (``m5.2xlarge``)
    * - Download file
      - Maximum object size, file-based
      - 50 TB
      - General purpose (``m5.2xlarge``)
    * - Upload file
      - Write to disk
      - 8 MB minus 1 byte, 8 MB plus 1 byte, 128 MB, 4 GB, 30 GB, 1 TB
      - Compute optimized (``c5n``)
    * - Upload file
      - Maximum object size, file-based
      - 50 TB
      - Compute optimized (``c5n``)

The maximum object size test cases check that the measured metrics scale
predictably with the total object size. When the test transfers a set of
increasingly large objects (50 GB or larger, up to 50 TB), the following MUST
hold:

* Peak memory usage MUST remain constant relative to the total object size.
* Transfer throughput MUST approach linear scaling with the total object size.
* CPU utilization MAY approach linear scaling with the total object size. The
  linear increase SHOULD be minor.

These requirements do not assume particular hardware or configured limits.
Deviations that result from such limits do not necessarily indicate
non-compliance.

Multi-object operations
-----------------------

.. list-table::
    :header-rows: 1
    :widths: 25 20 35 20

    * - Operation
      - Test case
      - Object set
      - Instance type
    * - Download directory
      - tmpfs
      - 1000 files of 1 byte
      - General purpose (``m5.2xlarge``)
    * - Upload directory
      - Disk
      - 1000 files of 4 KB, 1000 files of 16 MB, 100 files of 5 GB
      - Compute optimized (``c5n``)

----------
Test cases
----------

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `download-directory-cross-platform-compatibility.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/download-directory-cross-platform-compatibility.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/download-directory-cross-platform-compatibility.schema.json>`__:
  S3 transfer manager download directory cross platform compatibility cases. 9
  tests.
* `download-directory.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/download-directory.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/download-directory.schema.json>`__:
  S3 transfer manager download directory cases. 10 tests.
* `download-single-object.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/download-single-object.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/download-single-object.schema.json>`__:
  S3 transfer manager download single object cases. 13 tests.
* `upload-directory-cross-platform-compatibility.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/upload-directory-cross-platform-compatibility.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/upload-directory-cross-platform-compatibility.schema.json>`__:
  S3 transfer manager upload directory cross platform compatibility cases. 4
  tests.
* `upload-directory.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/upload-directory.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/upload-directory.schema.json>`__:
  S3 transfer manager upload directory cases. 10 tests.
* `upload-single-object.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/upload-single-object.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/s3-transfer-manager/tests/upload-single-object.schema.json>`__:
  S3 transfer manager upload single object cases. 10 tests.
