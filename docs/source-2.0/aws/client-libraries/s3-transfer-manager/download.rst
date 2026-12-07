.. _aws-client-libraries-s3-transfer-manager-download:

========
Download
========

The download operation retrieves an object from AWS S3 into a local file or
a stream. The transfer manager downloads the object as a single request or, when
the object is large enough, as a multipart download. A transfer manager MAY
expose separate operations for different destinations, such as a file path and
another kind of stream.

A transfer manager MUST provide a way for the caller to cancel the request on
the client side. The cancellation behavior for each destination is described in
:ref:`aws-client-libraries-s3-transfer-manager-download-destinations`.


--------------------
Request and response
--------------------

The download request type MUST:

* Use a name that is a transformation of ``DownloadRequest``.
* Include the download request members listed in
  :ref:`aws-client-libraries-s3-transfer-manager-configuration`.

The download response type MUST:

* Use a name that is a transformation of ``DownloadResponse``.
* Include the download response members listed in
  :ref:`aws-client-libraries-s3-transfer-manager-configuration`. In particular, it
  contains the checksum value members and the checksum type.


-----------------------------
Resolving checksum validation
-----------------------------

A download can validate two kinds of checksum. A stored checksum is the checksum
that AWS S3 stores with the object and returns in the response. A stream
checksum is a checksum that AWS S3 computes over the response bytes as it
sends them. The caller requests it with the ``StreamChecksumAlgorithm`` member
of the download request, which names the algorithm. The transfer manager
resolves the two independently, so a download can end up with both, one, or
neither enabled.

The transfer manager MUST resolve whether to validate stored checksums as
follows:

1. If the caller set ``ChecksumMode`` to ``ENABLED`` in the download request,
   validation is enabled.
2. Otherwise, if ``responseChecksumValidation`` resolves to ``WHEN_SUPPORTED``,
   validation is enabled.
3. Otherwise validation is disabled.

The transfer manager MUST resolve whether to validate stream checksums as
follows:

1. If the caller set ``StreamChecksumAlgorithm`` in the download request,
   validation is enabled with that algorithm.
2. Otherwise, if ``responseChecksumValidation`` resolves to ``WHEN_SUPPORTED``,
   validation is enabled with the client default stream checksum algorithm.
3. Otherwise validation is disabled.

When stored checksum validation is enabled, the transfer manager MUST set
``ChecksumMode`` to ``ENABLED`` on every ``GetObject`` request it sends for the
download. When stream checksum validation is enabled, it MUST set
``StreamChecksumAlgorithm`` on every one of those requests to the resolved
algorithm.

When a response carries both a stored checksum and a stream checksum, the
transfer manager MUST prefer the stored checksum and skip stream checksum
validation.


---------
Algorithm
---------

The following algorithm summarizes the download operation. The sections below
define each step in detail. The first figure shows the interactions for a part
GET download to a file, and the second figure shows every decision of the
algorithm for both part GET and ranged GET.

.. image:: ./download-single-object.png
    :width: 801
    :alt: A sequence diagram of a download to a local file. The caller invokes
        the download operation and the transfer manager returns immediately.
        The transfer manager sends a GetObject request with partNumber 1 and
        receives the streamed data and the GetObject response. It checks
        PartsCount. When PartsCount is 1 it returns the response. When
        PartsCount is greater than 1 it sends the remaining part GET requests
        in parallel in a loop, receives the streamed data and a GetObject
        response for each, and then returns the response to the caller.

.. image:: ./download-flowchart.png
    :width: 1000
    :alt: A flowchart of the download algorithm. The transfer manager resolves
        the checksum validation configuration and then branches on
        multipartDownloadType. For PART, it creates a GetObject request with
        partNumber 1 and ChecksumMode if enabled, sends it, parses the total
        length from ContentRange, and checks PartsCount. When PartsCount is 1 it
        creates the download response and the download is a single part. When
        PartsCount is greater than 1 it saves the ETag, requests the remaining
        parts with PartNumber set and IfMatch set to the saved ETag, validates
        each part response, validates that the number of part requests equals
        PartsCount, and creates the download response with ContentLength,
        ContentRange, and cleared composite checksums. For RANGE, it creates a
        GetObject request with range bytes=0-targetPartSizeBytes-1 and
        ChecksumMode if enabled, sends it, parses the total length from
        ContentRange, and compares it with the delivered ContentLength. When the
        lengths are equal it returns the response. Otherwise it validates that
        ContentLength equals targetPartSizeBytes, saves the ETag, calculates the
        number of requests, requests the remaining ranges with IfMatch set to
        the saved ETag, validates each range response, validates the number of
        ranged requests, and creates the download response. A validation or
        request failure in the part or range responses cancels all ongoing
        requests and returns an error. Every path that produces a response then
        reaches a decision on whether checksum validation is enabled. When it
        is, the transfer manager validates the checksum of each part or range
        and the full object checksum if available, and returns a checksum error
        if validation fails. Otherwise the download is complete.

1. Resolve checksum validation, as described above.
2. Resolve ``multipartDownloadType``. For ``PART``, go to step 3. For
   ``RANGE``, go to step 10.
3. Send a ``GetObject`` request for part 1, with ``ChecksumMode`` and
   ``StreamChecksumAlgorithm`` set as resolved.
4. Parse the total content length from ``ContentRange`` and read ``PartsCount``.
5. If ``PartsCount`` is 1, create the download response and go to step 18.
6. Otherwise save the ``ETag`` and request the remaining parts, with
   ``PartNumber`` set and ``IfMatch`` set to the saved ``ETag``.
7. Validate each part response. If a validation or a request fails, cancel all
   ongoing requests and return an error.
8. Validate that the number of part GET requests sent equals ``PartsCount``.
9. Create the download response, with ``ContentLength``, ``ContentRange``, and
   the composite checksum handling, and go to step 18.
10. Send a ``GetObject`` request for the first range,
    ``bytes=0-{targetPartSizeBytes - 1}``, with ``ChecksumMode`` and
    ``StreamChecksumAlgorithm`` set as resolved.
11. Parse the total content length from ``ContentRange``.
12. Compare it with the length of the payload delivered. If they are equal,
    return the response and go to step 18.
13. Otherwise validate that the delivered payload length equals
    ``targetPartSizeBytes``, save the ``ETag``, and calculate the number of
    requests.
14. Request the remaining ranges, with ``Range`` set and ``IfMatch`` set to the
    saved ``ETag``.
15. Validate each range response. If a validation or a request fails, cancel all
    ongoing requests and return an error.
16. Validate that the number of ranged GET requests sent equals the number from
    step 13.
17. Create the download response, with ``ContentLength``, ``ContentRange``, and
    the composite checksum handling.
18. If checksum validation is enabled, validate the checksum of each part or
    range and, if available, the full object checksum. If validation fails,
    return a checksum error. Otherwise the download is complete.


----------------------
Part GET or ranged GET
----------------------

The transfer manager MUST resolve ``multipartDownloadType`` first. The value
selects the algorithm in the sections below.

Part GET
--------

Step 1: request the first part
    Create a ``GetObject`` request that copies all members of the download
    request, as described in :ref:`aws-client-libraries-s3-transfer-manager-configuration`.
    Set ``partNumber`` to 1. If checksum validation is enabled, set
    ``ChecksumMode`` and ``StreamChecksumAlgorithm`` as resolved above.

Step 2: send the request
    Send the request and wait for the response without blocking, if the
    language supports it.

Step 3: inspect the response
    Parse the total content length from the ``ContentRange`` of the response.
    The length is the number after the ``/`` delimiter. For example, given
    ``ContentRange`` of ``bytes 0-1/5``, the total content length is 5. Save the
    value. Then check ``PartsCount``.

    * If ``PartsCount`` is greater than 1, more parts are available. The
      transfer manager MUST save the ``ETag`` of the response and continue with
      step 4.
    * If ``PartsCount`` is 1, continue with step 7.

Step 4: request the remaining parts
    For each remaining part, create a ``GetObject`` request that copies all
    members of the request from step 1, and set ``PartNumber`` to the part
    number. The transfer manager MUST set ``IfMatch`` on each of these requests
    to the ``ETag`` saved in step 3.

Step 5: validate each part response
    If a validation fails or a request fails at any point, the transfer manager
    MUST cancel all ongoing requests and return an error to the caller. The
    transfer manager MUST validate the following:

    * For destinations to which the client writes parts in parallel, such as a
      file, the content range of the response aligns with the offset in the
      destination at which the part is written. For example, a part with content
      range ``bytes 8388608-16777215/33555032`` is written at offsets 8,388,608
      through 16,777,215.
    * The offset at which the client writes or validates a part MUST be derived
      from the actual sizes of the preceding parts received at runtime. The
      starting offset of a part is the last byte index of the previous
      sequential part plus one. The offset MUST NOT be calculated from an
      assumed uniform part size, such as
      ``targetPartSizeBytes * (partNumber - 1)`` or
      ``firstPartSize * (partNumber - 1)``. An object can be uploaded in parts of
      unequal sizes, not only with a smaller last part. For example, AWS S3
      Express One Zone has no minimum part size, so any part of an object in an
      S3 Express One Zone bucket can be smaller than 5 MiB. The transfer manager
      MUST support downloading such objects.

Step 6: validate the part count
    After all requests are sent, the transfer manager MUST validate that the
    number of part GET requests sent equals the ``PartsCount`` from step 3.

Step 7: create the download response
    Copy the members of the ``GetObject`` response from step 1 into the download
    response, and set:

    * ``ContentLength`` to the total content length saved in step 3.
    * ``ContentRange`` to ``bytes 0-(ContentLength - 1)/ContentLength``.
    * If ``ChecksumType`` is ``COMPOSITE``, all checksum value members to null.
      The checksum value that a part GET returns is not the composite checksum
      of the entire object.

Ranged GET
----------

Step 1: request the first range
    Create a ``GetObject`` request that copies all members of the download
    request. Set ``Range`` to ``bytes=0-{targetPartSizeBytes - 1}``. If checksum
    validation is enabled, set ``ChecksumMode`` and ``StreamChecksumAlgorithm``
    as resolved above.

Step 2: send the request
    Send the request and wait for the response without blocking, if the
    language supports it.

Step 3: parse the total content length
    Parse the total content length from the ``ContentRange`` of the response, as
    in step 3 of part GET, and save the value.

Step 4: compare lengths
    Compare the total content length with the length of the payload the response
    delivered.

    * If they are equal, the response contains all the data. The download is
      complete. Return the response.
    * If they differ, more data is available. The transfer manager MUST validate
      that the delivered payload length equals ``targetPartSizeBytes``, then
      continue with step 5.

Step 5: calculate the request count
    Save the ``ETag`` of the response. Calculate the number of ranged GET
    requests needed to cover the total content length in steps of
    ``targetPartSizeBytes``, rounding up, and save it.

Step 6: request the remaining ranges
    For each remaining range, create a ``GetObject`` request that copies all
    members of the request from step 1 and set ``Range`` to the range. The
    transfer manager MUST set ``IfMatch`` on each of these requests to the
    ``ETag`` saved in step 5.

Step 7: validate each range response
    If a validation fails or a request fails at any point, the transfer manager
    MUST cancel all ongoing requests and return an error to the caller. The
    transfer manager MUST validate the following:

    * The ``ContentRange`` of each response matches the range that was requested.
    * For destinations to which the client writes parts in parallel, such as a
      file, the content range of the response aligns with the offset in the
      destination at which the part is written.

Step 8: validate the request count
    After all requests are sent, the transfer manager MUST validate that the
    number of ranged GET requests sent equals the number saved in step 5.

Step 9: create the download response
    Copy the members of the ``GetObject`` response from step 3 into the download
    response, and set ``ContentLength``, ``ContentRange``, and the checksum value
    members as described in step 7 of part GET.


-------------------
Checksum validation
-------------------

If checksum validation is enabled, the transfer manager MUST validate the
checksum of each individual ranged GET or part GET response when the response
contains a checksum for that range or part. This applies to every path that
produces a download response, including a download that needs only one request.
If the validation fails, the transfer manager returns a checksum error to the
caller.

If the response contains a full object checksum and the checksum is a CRC
algorithm, the transfer manager MUST also validate the checksum of the entire
object. The transfer manager MAY validate non-CRC full object checksums if it
calculates checksums while the data is read. Full object checksum validation is
not required when the response does not contain a full object checksum.

A transfer manager MAY validate the full object checksum using any
implementation, and compare the result with the checksum that AWS S3
returned. Two options are:

* For destinations to which the client writes parts serially, calculate the
  checksum while reading from the AWS S3 response stream.
* For destinations to which the client writes parts in parallel, combine the
  part checksums into the full object checksum. This applies to CRC checksums.


.. _aws-client-libraries-s3-transfer-manager-download-destinations:

--------------------------
Destination considerations
--------------------------

File I/O handling varies across languages, runtimes, and platforms. This
section gives guidelines for file destinations and requirements for stream
destinations.

File-based download
-------------------

File write mode
    If the destination file exists, the transfer manager SHOULD overwrite it by
    default. It MAY expose an option to fail if the file exists.

Failure handling
    The transfer manager SHOULD download to a file in the same directory as the
    destination, with the suffix ``.s3tmp.{uniqueIdentifier}``, where
    ``uniqueIdentifier`` is at most 8 characters. The suffix indicates that the
    download is in progress. After all content is written, the transfer manager
    renames the temporary file to the destination with an atomic rename
    operation. If an error occurs, the transfer manager deletes the temporary
    file. The transfer manager SHOULD register cleanup handlers that remove the
    temporary file if the process terminates unexpectedly, if the language
    supports it.

    The transfer manager MUST NOT validate the available disk space before the
    download, because the check can introduce race conditions and false
    failures.

Cross-platform compatibility
    The transfer manager MUST include tests that verify behavior on Linux,
    Windows, and macOS.

Writing to the destination
    * For a single object download, the transfer manager MUST stream the body
      and write it to disk without buffering the full body in memory.
    * For a multipart download:

      * If the full object checksum is calculated by combining part checksums
        and the language supports concurrent writes to arbitrary offsets of a
        file, the transfer manager MUST stream the body of each part and write
        it to its offset in the file without buffering any part fully in
        memory.
      * If the full object checksum is calculated while the data is read, the
        transfer manager MAY buffer full parts in memory while flushing is
        blocked on updating the running checksum.
      * If the destination file is opened in append mode, the transfer manager
        MUST write parts serially. It MAY buffer full parts to handle head-of-line
        blocking.

An example default workflow for a file destination is:

1. Generate a unique identifier of at most 8 characters. Check whether a file
   named ``{destinationFileName}.s3tmp.{uniqueIdentifier}`` exists in the
   destination directory. If it exists, generate another identifier and repeat.
   Otherwise create the temporary file. For the destination
   ``downloads/foobar.txt``, the temporary file is
   ``downloads/foobar.txt.s3tmp.{uniqueIdentifier}``.
2. Write the object to the temporary file.
3. On success, rename the temporary file to the destination. Use an atomic rename
   where the platform supports it. If the platform does not support atomic
   rename, check whether the destination exists, delete it if it does, and then
   rename the temporary file. If the rename fails, delete the temporary file and
   fail with an error message that includes the reason for the rename failure.
4. On failure or cancellation at any point, delete the temporary file.

Stream-based download
---------------------

Failure handling
    If the request fails or the caller cancels it at any point, the transfer
    manager MUST release any data it buffered in memory.

Writing to the destination
    * For a single object download, the transfer manager MUST stream the body
      and write it to the destination stream without buffering the full body in
      memory.
    * For a multipart download to a seekable stream, the transfer manager MUST
      stream the body of each part and write it to its offset in the stream
      without buffering any part fully in memory.
    * For a multipart download to a stream that is not seekable, the transfer
      manager MUST write parts to the stream serially. While it writes one part,
      the transfer manager MUST download and fully buffer subsequent parts in
      memory, so that the ``GetObject`` requests run in parallel.
