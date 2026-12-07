.. _aws-client-libraries-s3-transfer-manager-upload:

======
Upload
======

The upload operation sends a local file or a stream of *known* content length
to AWS S3. The transfer manager chooses between a single ``PutObject``
request and a multipart upload based on the content length. A transfer manager
MAY expose separate operations for different sources, such as a file path and
another kind of stream.

A transfer manager MUST provide a way for the caller to cancel the operation on
the client side, if the language and runtime support cancellation.


--------------------
Request and response
--------------------

The upload request type MUST:

* Use a name that is a transformation of ``UploadRequest``.
* Include the upload request members listed in
  :ref:`aws-client-libraries-s3-transfer-manager-configuration`.
* Include a dedicated content length member if the client cannot obtain the
  content length from the source in another way. If the language lets callers
  set the content length on the stream through a separate API, the request type
  does not need this member.

The upload response type MUST use a name that is a transformation of
``UploadResponse`` and include the upload response members listed in
:ref:`aws-client-libraries-s3-transfer-manager-configuration`.


---------
Algorithm
---------

The following algorithm summarizes the upload operation. The sections below
define each step in detail. The first figure shows the interactions between the
caller, the transfer manager, and AWS S3, and the second figure shows every
decision of the algorithm.

.. image:: ./upload-single-object.png
    :width: 780
    :alt: A sequence diagram of an upload. The caller invokes the upload
        operation and the transfer manager returns immediately. The transfer
        manager checks the content length. For a small object it sends one
        PutObject request with the streamed data and receives the PutObject
        response. For a large object it sends CreateMultipartUpload, sends the
        UploadPart requests with streamed data in parallel in a loop, sends
        CompleteMultipartUpload, and receives its response. In both cases the
        transfer manager then returns the upload response to the caller.

.. image:: ./upload-flowchart.png
    :width: 1000
    :alt: A flowchart of the upload algorithm. The first decision compares the
        content length with multipartUploadThresholdBytes. A smaller length
        takes the single object path. The transfer manager creates a PutObject
        request, copies the members of the upload request, enables checksum
        calculation when a checksum is provided or requestChecksumCalculation
        resolves to WHEN_SUPPORTED, and sends the request. A successful
        request returns the upload response and a failed request returns an
        error. Any other length takes the multipart path. The transfer manager
        determines the part size and part count as the greater of
        targetPartSizeBytes and the content length divided by 10,000, resolves
        requestChecksumCalculation, and sends CreateMultipartUpload with the
        copied members. When the checksum conditions are met it sets
        ChecksumType to FULL_OBJECT and sets ChecksumAlgorithm. It then
        constructs the UploadPart requests with sequential, thread-safe part
        numbers and sends them, possibly out of order. When
        requestChecksumCalculation is WHEN_SUPPORTED it calculates part
        checksums. It validates the checksums, the part count, the part sizes,
        and the content ranges. A failed validation aborts the multipart upload,
        cancels in-progress transfers, and returns an error. When all
        validations pass, the transfer manager constructs
        CompleteMultipartUpload with MpuObjectSize and the full object checksum
        if available, and sends it. A successful request is converted to the
        upload response and returned. A failed request logs a warning with the
        upload ID and returns an error.

1. Compare the content length of the source with
   ``multipartUploadThresholdBytes``. If the content length is smaller, go to
   step 2. Otherwise go to step 6.
2. Build a ``PutObject`` request and copy the members of the upload request.
3. If the upload request contains a checksum value, set the matching checksum
   value member. Otherwise, if ``requestChecksumCalculation`` resolves to
   ``WHEN_SUPPORTED``, enable checksum calculation for the request.
4. Send the ``PutObject`` request.
5. If the request succeeds, copy the members of the ``PutObject`` response into
   the upload response and return it. If the request fails, return the error.
   The single object upload is complete.
6. Determine the part size and the number of parts, as the greater of
   ``targetPartSizeBytes`` and ``ceil(contentLength / 10000)``. Save the part
   count.
7. Resolve ``requestChecksumCalculation``.
8. Send ``CreateMultipartUpload`` with the members copied from the upload
   request. If the upload request contains a full object checksum value, set
   ``ChecksumType`` to ``FULL_OBJECT`` and set ``ChecksumAlgorithm``.
9. Construct the ``UploadPart`` requests. Assign part numbers sequentially, in
   a thread-safe way.
10. Send the ``UploadPart`` requests. They MAY be sent out of order. If
    ``requestChecksumCalculation`` resolves to ``WHEN_SUPPORTED``, calculate the
    checksum of each part. A full object checksum is not calculated by default.
11. Validate that the checksums match, the part count, the part sizes, and, for
    sources read in parallel, the alignment of the part numbers with the offsets
    of the parts in the source.
12. If a validation fails, send ``AbortMultipartUpload``, cancel the in-progress
    part transfers, and return an error.
13. Construct the ``CompleteMultipartUpload`` request. Set ``MpuObjectSize``, the
    part checksums, and the full object checksum if one is available.
14. Send the ``CompleteMultipartUpload`` request. If it succeeds, copy the members
    of its response into the upload response and return it. If it fails, log a
    warning that includes the multipart upload ID and the reason, and return the
    error.


---------------------------------
Single object or multipart upload
---------------------------------

The transfer manager MUST compare the content length of the source with
``multipartUploadThresholdBytes``. If the content length is smaller than the
threshold, the transfer manager MUST use a single object upload. Otherwise it
MUST use a multipart upload.


--------------------
Single object upload
--------------------

The transfer manager MUST send one ``PutObject`` request. It MUST copy members
from the upload request to the ``PutObject`` request. If the upload request
contains a checksum value, the transfer manager MUST set the matching checksum
value member of the ``PutObject`` request. The transfer manager MUST validate at
runtime that all members with the same name are copied.

If the upload request contains no checksum value and
``requestChecksumCalculation`` resolves to ``WHEN_SUPPORTED``, the transfer
manager MUST enable checksum calculation for the request.

If the request succeeds, the transfer manager copies the members of the
``PutObject`` response to the upload response, as described in
:ref:`aws-client-libraries-s3-transfer-manager-configuration`, and returns it.
If the request fails, the transfer manager returns the error.


----------------
Multipart upload
----------------

Step 1: determine the part size and part count
    The part size MUST be the greater of ``targetPartSizeBytes`` and the ceiling
    of ``contentLength / 10,000``. For example, in pseudocode:
    ``partSize = max(targetPartSizeBytes, ceil(contentLength / 10000.0))``.
    The transfer manager MUST save the resulting number of parts for validation
    in step 6.

Step 2: resolve ``requestChecksumCalculation``
    When the option resolves to ``WHEN_SUPPORTED``, the transfer manager MUST
    enable checksum calculation for each ``UploadPart`` request.

Step 3: send ``CreateMultipartUpload``
    The transfer manager MUST copy members from the upload request to the
    ``CreateMultipartUpload`` request as described in
    :ref:`aws-client-libraries-s3-transfer-manager-configuration`.

    If the upload request contains a full object checksum value, the transfer
    manager MUST set:

    * ``ChecksumType`` to ``FULL_OBJECT``.
    * ``ChecksumAlgorithm`` to the algorithm the caller specified in the request,
      or to the client default algorithm if the caller specified none.

Step 4: construct the ``UploadPart`` requests
    The transfer manager MUST copy members from the upload request to each
    ``UploadPart`` request.

    The part number of each ``UploadPart`` request MUST be assigned
    sequentially, in the same order as the associated chunk of the input stream
    or file, and in a thread-safe way. ``UploadPart`` requests MAY be sent out of
    order.

Step 5: send the ``UploadPart`` requests
    If ``requestChecksumCalculation`` resolved to ``WHEN_SUPPORTED`` in step 2,
    the transfer manager MUST calculate the checksum of each part.

    The transfer manager MUST NOT calculate a full object checksum by default.
    If the caller provides a full object checksum value, the transfer manager
    MUST send it as described in step 7.

Step 6: validate the ``UploadPart`` requests
    The transfer manager MUST validate the following and fail the upload with an
    error if a validation fails:

    * The number of ``UploadPart`` requests sent equals the part count from
      step 1.
    * The content length of each ``UploadPart`` request equals the part size
      from step 1. The last part can be smaller.
    * For sources that the client reads in parallel, such as a file, the part
      number of each request matches the starting offset in the source from
      which the part was read. For example, with a part size of 8 MiB, part
      number 2 contains the bytes from offset 8,388,608 to 16,777,215 of the
      file.

Step 7: send ``CompleteMultipartUpload``
    The transfer manager MUST send ``CompleteMultipartUpload`` only after all
    ``UploadPart`` requests have succeeded. The transfer manager MUST copy
    members from the upload request to the ``CompleteMultipartUpload`` request
    as described in :ref:`aws-client-libraries-s3-transfer-manager-configuration`.

    The transfer manager MUST set ``MpuObjectSize`` to the length of the full
    content.

    If part checksum calculation is enabled, the transfer manager MUST include
    the checksum of each part in the list of completed parts.

    If the upload request contains a full object checksum value, the transfer
    manager MUST set:

    * ``ChecksumType`` to ``FULL_OBJECT``.
    * The matching checksum value member to the value the caller provided in the
      request, or, if the caller provided none and the transfer manager
      calculated a full object checksum, to the calculated value.

Step 8: convert the response
    The transfer manager MUST copy members from the ``CompleteMultipartUpload``
    response to the upload response.


Error handling
--------------

If any part fails, if a validation in step 6 fails, or if
``CompleteMultipartUpload`` fails, the transfer manager
MUST attempt to send an ``AbortMultipartUpload`` request and MUST cancel all
other in-progress part transfers for the object. The transfer manager MUST copy
members from the upload request to the ``AbortMultipartUpload`` request as
described in :ref:`aws-client-libraries-s3-transfer-manager-configuration`.

If ``CompleteMultipartUpload`` fails, the transfer manager MUST fail the upload
and MUST log a warning that includes the multipart upload ID and the reason for
the failure.


Full object checksums
---------------------

A transfer manager that calculates a full object checksum for a multipart upload
MAY choose any implementation. Two options are:

* For sources that the client reads serially, calculate the full object checksum
  while reading from the source.
* For sources that the client reads in parallel, combine the part checksums into
  the full object checksum. This applies to CRC checksums.


---------------------
Source considerations
---------------------

File-based upload
    For a single object upload, the transfer manager MUST stream the body
    without buffering the full body in memory.

    For a multipart upload, the transfer manager SHOULD stream the body of each
    part into its request and SHOULD NOT buffer any part fully in memory.

Stream-based upload
    For a single object upload, the transfer manager MAY buffer the body in
    memory. It SHOULD NOT free the memory until the upload succeeds.

    For a multipart upload, the transfer manager MAY buffer a part in memory. It
    SHOULD NOT free the memory until the upload of that part succeeds. While
    parts upload, the transfer manager MAY read later parts into memory and queue
    them for transfer. The content is read from the stream serially, and the
    transfer manager SHOULD upload buffered parts in parallel.
