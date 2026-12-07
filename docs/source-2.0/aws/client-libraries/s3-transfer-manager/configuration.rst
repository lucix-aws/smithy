.. _aws-client-libraries-s3-transfer-manager-configuration:

=============
Configuration
=============

A transfer manager MUST support the options in this page when the language and
runtime make that possible. All options are optional. A transfer manager MAY add
options that are idiomatic to its language or runtime, such as a custom thread
executor or a limit on the number of parallel requests. This specification does
not dictate how a transfer manager exposes the options.

If a transfer manager exposes settings in the AWS shared config file, it MUST
NOT diverge from the existing `AWS CLI S3 configuration`_.


-------
Options
-------

.. list-table::
    :header-rows: 1
    :widths: 22 48 15 15

    * - Option
      - Description
      - Type
      - Default
    * - ``s3Client``
      - The generated AWS S3 client that sends requests to AWS S3.
      - S3 client
      - A client with default settings, created by the transfer manager.
    * - ``targetPartSizeBytes``
      - The target part size of a multipart transfer. It does not apply to the
        last part. The actual part size can be larger when the configured value
        would require more than 10,000 parts. It does not apply to downloads
        when ``multipartDownloadType`` is ``PART``.
      - integer
      - 8 MiB
    * - ``multipartUploadThresholdBytes``
      - The object size, in bytes, at which an upload becomes a multipart
        upload.
      - integer
      - 16 MiB
    * - ``requestChecksumCalculation``
      - When a checksum is calculated for a request. Valid values are
        ``when_supported`` and ``when_required``. The value takes precedence
        over the same option on the S3 client.
      - enum
      - ``when_supported``
    * - ``responseChecksumValidation``
      - When a checksum in a response is validated. Valid values are
        ``when_supported`` and ``when_required``. The value takes precedence
        over the same option on the S3 client.
      - enum
      - ``when_supported``
    * - ``multipartDownloadType``
      - How the transfer manager performs a multipart download. Valid values
        are ``RANGE`` and ``PART``.
      - enum
      - ``PART``


--------------------------
Request and response types
--------------------------

Depending on the size of the object, a transfer manager converts a single
upload or download request into different AWS S3 requests. An upload request
becomes either one ``PutObject`` request or a set of ``CreateMultipartUpload``,
``UploadPart``, and ``CompleteMultipartUpload`` requests, and a failed upload
can add an ``AbortMultipartUpload`` request. The input type therefore needs the
members that are common to ``PutObject`` and ``CreateMultipartUpload``, and the
output type needs the members that are common to the ``PutObject`` and
``CompleteMultipartUpload`` responses.

A transfer manager MUST define its own input and output types for upload and
download. It MUST NOT reuse the generated AWS S3 request and response types.

The transfer manager MAY name members according to language conventions.

The following members are the required members of each type. Each is a member of
a generated AWS S3 shape of the same name. The upload response draws its
members from both the ``PutObject`` response and the
``CompleteMultipartUpload`` response, because either operation can produce it.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Type
      - Members
    * - Upload request
      - Members of ``PutObject``: ``ACL``, ``Bucket``, ``BucketKeyEnabled``,
        ``CacheControl``, ``ChecksumAlgorithm``, ``ChecksumCRC32``,
        ``ChecksumCRC32C``, ``ChecksumCRC64NVME``, ``ChecksumSHA1``,
        ``ChecksumSHA256``, ``ContentDisposition``, ``ContentEncoding``,
        ``ContentLanguage``, ``ContentType``, ``ExpectedBucketOwner``,
        ``Expires``, ``GrantFullControl``, ``GrantRead``, ``GrantReadACP``,
        ``GrantWriteACP``, ``IfMatch``, ``IfNoneMatch``, ``Key``, ``Metadata``,
        ``ObjectLockLegalHoldStatus``, ``ObjectLockMode``,
        ``ObjectLockRetainUntilDate``, ``RequestPayer``,
        ``SSECustomerAlgorithm``, ``SSECustomerKey``, ``SSECustomerKeyMD5``,
        ``SSEKMSEncryptionContext``, ``SSEKMSKeyId``, ``ServerSideEncryption``,
        ``StorageClass``, ``Tagging``, ``WebsiteRedirectLocation``.
    * - Upload response
      - ``Bucket``, ``BucketKeyEnabled``, ``ChecksumCRC32``, ``ChecksumCRC32C``,
        ``ChecksumCRC64NVME``, ``ChecksumSHA1``, ``ChecksumSHA256``,
        ``ChecksumType``, ``ETag``, ``Expiration``, ``Key``, ``Location``,
        ``RequestCharged``, ``SSECustomerAlgorithm``, ``SSECustomerKeyMD5``,
        ``SSEKMSEncryptionContext``, ``SSEKMSKeyId``, ``ServerSideEncryption``,
        ``Size``, ``VersionId``.
    * - Download request
      - Members of ``GetObject``: ``Bucket``, ``ChecksumMode``,
        ``ExpectedBucketOwner``, ``IfMatch``, ``IfModifiedSince``,
        ``IfNoneMatch``, ``IfUnmodifiedSince``, ``Key``, ``RequestPayer``,
        ``ResponseCacheControl``, ``ResponseContentDisposition``,
        ``ResponseContentEncoding``, ``ResponseContentLanguage``,
        ``ResponseContentType``, ``ResponseExpires``, ``SSECustomerAlgorithm``,
        ``SSECustomerKey``, ``SSECustomerKeyMD5``, ``VersionId``.
    * - Download response
      - Members of the ``GetObject`` response: ``AcceptRanges``,
        ``BucketKeyEnabled``, ``CacheControl``, ``ChecksumCRC32``,
        ``ChecksumCRC32C``, ``ChecksumCRC64NVME``, ``ChecksumSHA1``,
        ``ChecksumSHA256``, ``ChecksumType``, ``ContentDisposition``,
        ``ContentEncoding``, ``ContentLanguage``, ``ContentLength``,
        ``ContentRange``, ``ContentType``, ``DeleteMarker``, ``ETag``,
        ``Expiration``, ``Expires``, ``ExpiresString``, ``LastModified``,
        ``Metadata``, ``MissingMeta``, ``ObjectLockLegalHoldStatus``, ``ObjectLockMode``,
        ``ObjectLockRetainUntilDate``, ``PartsCount``, ``ReplicationStatus``,
        ``RequestCharged``, ``Restore``, ``SSECustomerAlgorithm``,
        ``SSECustomerKeyMD5``, ``SSEKMSKeyId``, ``ServerSideEncryption``,
        ``StorageClass``, ``TagCount``, ``VersionId``,
        ``WebsiteRedirectLocation``.

The download request also has an optional ``StreamChecksumAlgorithm`` member,
which requests a stream checksum from AWS S3. It is described in
:ref:`aws-client-libraries-s3-transfer-manager-download`.

The upload request is also the source of the members of the underlying requests.
When the transfer manager builds each underlying request it copies only the
members that the underlying operation accepts:

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Underlying request
      - Members copied from the upload request
    * - ``PutObject``
      - All members of the upload request.
    * - ``CreateMultipartUpload``
      - All members of the upload request except the five ``Checksum*`` value
        members (``ChecksumCRC32``, ``ChecksumCRC32C``, ``ChecksumCRC64NVME``,
        ``ChecksumSHA1``, ``ChecksumSHA256``), ``IfMatch``, and ``IfNoneMatch``.
    * - ``UploadPart``
      - ``Bucket``, ``ChecksumAlgorithm``, ``ExpectedBucketOwner``, ``Key``,
        ``RequestPayer``, ``SSECustomerAlgorithm``, ``SSECustomerKey``,
        ``SSECustomerKeyMD5``.
    * - ``CompleteMultipartUpload``
      - ``Bucket``, the five ``Checksum*`` value members, ``ExpectedBucketOwner``,
        ``IfMatch``, ``IfNoneMatch``, ``Key``, ``RequestPayer``,
        ``SSECustomerAlgorithm``, ``SSECustomerKey``, ``SSECustomerKeyMD5``.
    * - ``AbortMultipartUpload``
      - ``Bucket``, ``ExpectedBucketOwner``, ``Key``, ``RequestPayer``.

The upload response is built from the ``PutObject`` response for a single
object upload and from the ``CompleteMultipartUpload`` response for a multipart
upload. The download response is built from the ``GetObject`` response. The
transfer manager copies only the members listed for each source response:

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Source response
      - Members copied to the response type
    * - ``PutObject`` response (single object upload)
      - ``BucketKeyEnabled``, ``ChecksumCRC32``, ``ChecksumCRC32C``,
        ``ChecksumCRC64NVME``, ``ChecksumSHA1``, ``ChecksumSHA256``,
        ``ChecksumType``, ``ETag``, ``Expiration``, ``RequestCharged``,
        ``SSECustomerAlgorithm``, ``SSECustomerKeyMD5``,
        ``SSEKMSEncryptionContext``, ``SSEKMSKeyId``, ``ServerSideEncryption``,
        ``Size``, ``VersionId``.
    * - ``CompleteMultipartUpload`` response (multipart upload)
      - ``Bucket``, ``BucketKeyEnabled``, ``ChecksumCRC32``, ``ChecksumCRC32C``,
        ``ChecksumCRC64NVME``, ``ChecksumSHA1``, ``ChecksumSHA256``,
        ``ChecksumType``, ``ETag``, ``Expiration``, ``Key``, ``Location``,
        ``RequestCharged``, ``SSEKMSKeyId``, ``ServerSideEncryption``,
        ``VersionId``.
    * - ``GetObject`` response (download)
      - ``AcceptRanges``, ``BucketKeyEnabled``, ``CacheControl``,
        ``ChecksumCRC32``, ``ChecksumCRC32C``, ``ChecksumCRC64NVME``,
        ``ChecksumSHA1``, ``ChecksumSHA256``, ``ChecksumType``,
        ``ContentDisposition``, ``ContentEncoding``, ``ContentLanguage``,
        ``ContentLength``, ``ContentRange``, ``ContentType``, ``DeleteMarker``,
        ``ETag``, ``Expiration``, ``Expires``, ``ExpiresString``,
        ``LastModified``, ``Metadata``, ``MissingMeta``,
        ``ObjectLockLegalHoldStatus``, ``ObjectLockMode``,
        ``ObjectLockRetainUntilDate``, ``PartsCount``, ``ReplicationStatus``,
        ``RequestCharged``, ``Restore``, ``SSECustomerAlgorithm``,
        ``SSECustomerKeyMD5``, ``SSEKMSKeyId``, ``ServerSideEncryption``,
        ``StorageClass``, ``TagCount``, ``VersionId``,
        ``WebsiteRedirectLocation``.

The ``PutObject`` response does not carry ``Bucket``, ``Key``, or ``Location``,
and the ``CompleteMultipartUpload`` response does not carry
``SSECustomerAlgorithm``, ``SSECustomerKeyMD5``, ``SSEKMSEncryptionContext``, or
``Size``. The corresponding members of the upload response are therefore not
set when the response comes from that operation.

Where the language allows, the transfer manager MUST validate at build time that
each copied member has the same name and type as the member it is copied from.
A transfer manager whose types exist only at runtime is exempt from the build
time validation. The transfer manager MUST include tests that verify that every
member in the tables above is copied.


-----------------
Memory management
-----------------

A transfer manager that buffers parts for stream-based or file-based downloads
SHOULD enforce a limit on the memory used by buffered parts. The recommended
default limit is 8 GiB. A transfer manager MAY compute the default limit
dynamically, for example from the number of concurrent connections or the
resolved part size.

A transfer manager SHOULD support backpressure. When the memory limit is
reached, it SHOULD pause the download of additional parts until buffer space
is available. The memory limit SHOULD be configurable through an option.

A transfer manager can express the limit in either of two ways.

* As a maximum number of parts held in memory, for example
  ``maxInMemoryParts``. The effective memory limit is
  ``maxInMemoryParts * partSize``.
* As a maximum number of buffered bytes, for example ``maxInMemoryBytes``. The
  transfer manager derives the number of parts it can hold as
  ``max(maxInMemoryBytes / partSize, 1)``, using integer division.

In both cases ``partSize`` is:

* For a download using ``PART``, the part size stored on the object.
* For a download using ``RANGE``, the configured ``targetPartSizeBytes``.
* For a multipart upload, ``targetPartSizeBytes``.


.. _AWS CLI S3 configuration: https://awscli.amazonaws.com/v2/documentation/api/latest/topic/s3-config.html
