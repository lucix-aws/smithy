.. _aws-client-libraries-s3-transfer-manager:

=======================
AWS S3 Transfer Manager
=======================

The AWS S3 Transfer Manager is a handwritten, high level library built on
top of a generated AWS S3 client. It moves objects and directories between a
local environment and AWS S3, and it uses multipart upload, part GET, and
ranged GET to transfer large objects in parallel. This page defines the
terminology and feature set. The remaining pages define configuration, each
transfer operation, progress reporting, and testing requirements.

The specification is independent of any programming language. Names of
configuration options, request members, and response members are conceptual.
A transfer manager MAY use different names that follow the conventions of its
language, and it MAY expose options through language-idiomatic mechanisms such
as builders, option functions, or command-line flags.

.. toctree::
    :maxdepth: 1

    configuration
    upload
    download
    directory-transfers
    progress
    testing


-----------
Terminology
-----------

ranged GET
    A `GetObject`_ request that uses the ``Range`` HTTP header to request a
    specific byte range of an object.

part GET
    A `GetObject`_ request that uses the ``partNumber`` query parameter to
    request a specific part of an object that was uploaded with multipart
    upload.

multipart upload
    Uploading a single object as a set of parts using the `UploadPart`_
    operation.

multipart download
    Downloading a single object as a set of parts using ranged GET or part GET.

multipart transfer
    A multipart upload or a multipart download.

single object upload
    Uploading a single object as-is using the `PutObject`_ operation.

single object download
    Downloading a single object as-is using the `GetObject`_ operation.

single object transfer
    A single object upload or a single object download.

file-based transfer
    A transfer where the input is a file path and the local data source or
    destination supports arbitrary parallel seeking to multiple, different
    offsets in persistent storage.

stream-based transfer
    A transfer where the local data source or destination is a continuous flow
    of bytes. The stream might support seeking to specific offsets.


----
Name
----

The name of the transfer manager MUST be a transformation of
``TransferManager`` that follows the naming conventions of the language. A
client MAY add a prefix such as ``S3`` or ``AWS`` if that is the convention of
the language. A command-line tool MAY choose a different name for its command.

The transfer manager MUST NOT be provided in the same namespace or package as
the generated AWS S3 client. It MUST be provided in a dedicated high level
namespace or package that depends on the generated AWS S3 client.


--------
Features
--------

A transfer manager SHOULD implement the following features:

* Upload an object with automatic multipart upload
  (:ref:`aws-client-libraries-s3-transfer-manager-upload`).
* Download an object with automatic multipart download
  (:ref:`aws-client-libraries-s3-transfer-manager-download`).
* Upload all files in a directory to a bucket, recursively or non-recursively
  (:ref:`aws-client-libraries-s3-transfer-manager-directory-transfers`).
* Download all objects in a bucket that share a key prefix to a local
  directory (:ref:`aws-client-libraries-s3-transfer-manager-directory-transfers`).
* Track transfer progress using progress listeners
  (:ref:`aws-client-libraries-s3-transfer-manager-progress`).

All public operations MUST be asynchronous, which means they return to the
caller immediately, unless that is not possible in the language or runtime.

This specification does not standardize file input and output behavior that
varies by language and runtime. Where file handling matters, the relevant pages
give guidelines instead of requirements.


---------------------------
User agent business metrics
---------------------------

A transfer manager MUST emit the following business metrics in the
``User-Agent`` header of the requests it sends. See
:ref:`aws-client-customizations-user-agent` for the header format.

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Feature ID
      - Emitted when
    * - ``S3_TRANSFER``
      - Any transfer manager operation is invoked.
    * - ``S3_TRANSFER_UPLOAD_DIRECTORY``
      - The upload directory operation is invoked.
    * - ``S3_TRANSFER_DOWNLOAD_DIRECTORY``
      - The download directory operation is invoked.


------------------------
Using the common runtime
------------------------

The AWS Common Runtime (CRT) provides an AWS S3 client with built-in
automatic multipart transfer, designed for maximum performance. A transfer
manager SHOULD use the AWS Common Runtime to implement transfers if that is
feasible in its language and runtime.


.. _GetObject: https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html
.. _PutObject: https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html
.. _UploadPart: https://docs.aws.amazon.com/AmazonS3/latest/API/API_UploadPart.html
