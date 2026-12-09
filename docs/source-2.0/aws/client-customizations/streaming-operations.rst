.. _aws-client-customizations-streaming:

====================
Streaming operations
====================

This page defines how an AWS client sends and receives a :ref:`data stream
<data-streams>`: a blob member marked with the :ref:`streaming-trait`. It
reconciles the behavior of several traits that apply to the same stream:
:ref:`requiresLength <requiresLength-trait>`, :ref:`httpChecksum
<aws.protocols#httpChecksum-trait>`, :ref:`awsChunked
<aws.api#awsChunked-trait>`, :ref:`unsignedPayload
<aws.auth#unsignedPayload-trait>` and :ref:`requestCompression
<requestCompression-trait>`. The pages for those traits define what each trait
means. This page defines how a client determines the stream length, computes
checksums, encodes and signs the body, and retries a request when the traits
are combined.

Terms used on this page:

request payload, response payload
    Data sent or received in the body of an HTTP request or response.

stream
    A potentially unbounded sequence of bytes.


Stream types
============

If an operation input or output is modeled as a data stream, a client MUST
model the member as a bounded or unbounded IO stream type that is native to the
client's language.

If the stream has the ``requiresLength`` trait, a client MUST either model the
input as a bounded stream type or require the caller to provide the size of the
stream as a separate input.

.. code-block:: smithy

    operation StreamingOperation {
        input := {
            @httpPayload
            body: StreamingBlob = ""
        }
    }

    @streaming
    blob StreamingBlob

A client MUST model the output of a streaming response as an unbounded IO
stream type that is native to the client's language.


Content length
==============

Readily available length
------------------------

A ``Content-Length`` header tells the service the size of the request body. For
a stream that has the ``requiresLength`` trait, the client sets
``Content-Length`` to the size of the stream, except when the stream also has
the ``awsChunked`` trait (see :ref:`aws-client-customizations-streaming-length-headers`).
A stream without ``requiresLength`` does not need ``Content-Length`` unless the
length is readily available.

A length is *readily available* when the client knows it before it sends the
request. The following cases are readily available:

* The request payload must be signed with Signature Version 4 and the client
  does not sign the body while streaming it. The client must read every byte of
  the payload to compute the signature, so it knows the length. This keeps the
  behavior compatible with existing clients and with the widest range of HTTP
  servers.
* The caller provided the length through a modeled ``Content-Length`` input. A
  client MUST use the modeled value and MUST NOT calculate the length when the
  caller specified it.

A client MUST fail the request if it determines that the ``Content-Length``
header must be set but cannot calculate the length of the payload.

Call-time snapshot consistency
------------------------------

A client SHOULD provide data integrity through call-time snapshot consistency:
the client uploads the same content that the caller provided when it called the
operation. For a stream that requires a content length, the client enforces
this with the ``Content-Length`` that the caller provided or the client
calculated when the operation was called.

* If the stream has fewer bytes than the content length, the snapshot changed.
  The client MUST fail the call.
* If the stream has more bytes than the content length, the client cannot tell
  whether the snapshot changed. The client MUST send exactly the number of
  bytes in ``Content-Length`` and discard the rest.

A caller can opt in to further snapshot consistency by providing a checksum or
a content length in the operation input.

.. list-table::
    :header-rows: 1
    :widths: 25 25 25 25

    * - Case
      - Input
      - Stream
      - Result
    * - Fewer bytes
      - ``Content-Length`` of 1000
      - 500 bytes
      - The operation fails.
    * - More bytes
      - ``Content-Length`` of 1000
      - 1500 bytes
      - The client sends 1000 bytes.
    * - Modeled length
      - A modeled ``Content-Length`` input
      - Any
      - The client uses the modeled length and does not calculate another.


Order of request processing
===========================

A client that supports middleware or interceptors SHOULD determine the stream
size, compute checksums and encode the content in middleware or interceptors.
Callers MUST NOT be able to reorder or remove these components. The client MUST
perform the steps in this order:

1. Determine the stream size from the model or by calculation, and add the
   ``Content-Length`` header.
2. Compute the checksum and add the checksum trailer.
3. Content-encode the stream by splitting it into chunks.

A client that implements interceptors MUST perform these request mutations in
the interceptor hook that modifies the request immediately before it is
transmitted (``modifyBeforeTransmit`` or the equivalent hook).

A client that does not implement middleware or interceptors SHOULD NOT put this
logic in its signing logic or its HTTP transport logic. Mixing the logic with
signing or transport makes the behavior of the combined traits hard to reason
about and has caused incorrect requests.

When the operation has the ``requestCompression`` trait, the client compresses
the body before it content-encodes the stream.


.. _aws-client-customizations-streaming-aws-chunked:

Sending aws-chunked requests
============================

The :ref:`awsChunked trait <aws.api#awsChunked-trait>` defines when a client
encodes the body of a request as ``aws-chunked``. This section defines the
wire format, the headers that go with the encoding, and the interaction with
signing.

If the client does not know the trailer information ahead of time, for example
a checksum that the caller did not provide, the client MUST use ``aws-chunked``
content encoding while it streams the data. The encoding lets the client
compute the checksum while it streams the body and send it after the data.
If the client knows the trailer information ahead of time, the client MUST NOT
use ``aws-chunked`` encoding.

Wire format
-----------

``aws-chunked`` uses the chunk framing of HTTP chunked transfer coding
(`RFC 9112 section 7.1`_), carried in the ``Content-Encoding`` header instead of
``Transfer-Encoding``. The body is a sequence of chunks, a terminating
zero-length chunk, an optional trailer, and a final CRLF:

.. code-block:: text

    <hex-size>[;chunk-ext]\r\n           ; chunk size in hex, optional extensions
    <chunk-data>\r\n                     ; exactly <hex-size> octets, then CRLF
    ...                                  ; more chunks
    0[;chunk-ext]\r\n                    ; terminating zero-length chunk
    [trailer-name:trailer-value\r\n]...  ; zero or more trailer fields
    \r\n                                 ; end of message

Each chunk starts with its data size as a hexadecimal number. One or more chunk
extensions, each introduced by a semicolon, can follow the size. An example is
``chunk-signature=...`` on a signed request. The size and the extensions end
with CRLF, followed by exactly that many octets of data and a trailing CRLF. The
chunk size does not include the two CRLF bytes that frame the data. The
terminating chunk has size zero and can carry chunk extensions. An optional
trailer, a sequence of ``name:value`` header fields such as checksums, follows
it, and a final CRLF ends the message.

The following example encodes a payload of 25 octets with a chunk size of 10,
without extensions:

.. code-block:: text

    A\r\n            (chunk size is ten octets)
    1234567890\r\n   (ten octets of data)
    A\r\n            (chunk size is ten octets)
    1234567890\r\n   (ten octets of data)
    5\r\n            (chunk size is five octets)
    12345\r\n        (five octets of data)
    0\r\n            (chunk size is zero octets, no more chunks)
    x-amz-checksum-crc32:78DeVw==\r\n   (trailer)
    \r\n             (end of message)

Chunk size
----------

Every chunk except the last MUST be at least 8 KiB. The last chunk can be
smaller than 8 KiB. A payload smaller than 8 KiB can be sent as one chunk of
the payload size. Clients SHOULD use a chunk size of at least 64 KiB for better
performance.

For example, a payload of 100 KiB with a chunk size of 64 KiB has two chunks of
64 KiB and 36 KiB, followed by the zero-length chunk and the checksum trailer.
A configuration that produces a non-final chunk smaller than 8 KiB is invalid
and the client MUST fail.

Content encodings and compression
---------------------------------

A client MUST support ``aws-chunked`` content encoding. The client applies
``aws-chunked`` after any other content encoding, such as ``gzip``, as
`RFC 7694`_ requires. When the operation uses request compression, the client
compresses the body first and then encodes the compressed stream. The
``Content-Encoding`` header lists the encodings in the order the client applied
them:

.. code-block:: text

    Content-Encoding: gzip,aws-chunked

AWS S3 stores the object without the ``aws-chunked`` value in
``Content-Encoding``. If ``aws-chunked`` is the only value, S3 treats the header
as empty and does not return it when the object is retrieved.

Buffering
---------

A client SHOULD content-encode the stream with double buffering and SHOULD make
the buffer size configurable. Underlying streams can return a variable number
of bytes for each read. A client that encodes directly from such a stream can
produce chunks smaller than the minimum chunk size.

.. _aws-client-customizations-streaming-length-headers:

Length headers and chunked transfer coding
------------------------------------------

If a stream has both the ``requiresLength`` and ``awsChunked`` traits, the
client MUST set the ``x-amz-decoded-Content-Length`` header to the length of
the unencoded content and MUST NOT set the ``Content-Length`` header. The
encoded length is not known when the request starts, so the client MUST send the
request with ``Transfer-Encoding: chunked`` when both of the following are true:

* The stream has both the ``requiresLength`` and ``awsChunked`` traits.
* The transport protocol is HTTP/1.1.

If the transport protocol is HTTP/2, the client MUST NOT use chunked transfer
encoding. Some HTTP clients, such as cURL, ignore the ``Transfer-Encoding``
header when they use HTTP/2.

When a stream has neither trait and the client has no readily available length,
the client sends the body as it is read. On HTTP/1.1 the request then uses
``Transfer-Encoding: chunked``.

.. list-table::
    :header-rows: 1
    :widths: 14 14 22 22 14 14

    * - ``requiresLength``
      - ``awsChunked``
      - ``Content-Length``
      - ``x-amz-decoded-Content-Length``
      - ``Content-Encoding: aws-chunked``
      - ``Transfer-Encoding: chunked``
    * - no
      - no
      - Set when the length is readily available
      - Not set
      - no
      - When no length is available (HTTP/1.1)
    * - yes
      - no
      - Set to the stream length. The client fails the request if it cannot
        determine the length.
      - Not set
      - no
      - no
    * - yes
      - yes
      - Not set
      - Set to the stream length
      - yes
      - yes (HTTP/1.1)

For a stream with ``requiresLength`` and ``awsChunked``, modeled inputs change
the result. A modeled ``Content-Length`` alone does not change the encoding:
the client still uses ``aws-chunked`` and chunked transfer coding, because the
trailer checksum is not known ahead of time. When the caller provides both
``Content-Length`` and a checksum, the client knows all trailer information
ahead of time. It MUST NOT use ``aws-chunked`` or chunked transfer coding, and
it sends the ``Content-Length`` and checksum headers.


Payload signing
===============

The auth traits of an operation, such as ``sigv4`` and ``sigv4a``, require a
client to hash the body of the request. A client chooses the
``x-amz-content-sha256`` value and the signing behavior from the following
combinations of traits and transport:

.. list-table::
    :header-rows: 1
    :widths: 12 12 10 24 24 18

    * - ``awsChunked``
      - ``unsignedPayload``
      - TLS
      - ``x-amz-content-sha256``
      - Signature
      - Chunks
    * - yes
      - yes
      - yes
      - ``STREAMING-UNSIGNED-PAYLOAD-TRAILER``
      - Headers only
      - No chunk signatures
    * - yes
      - no
      - yes
      - ``STREAMING-AWS4-HMAC-SHA256-PAYLOAD-TRAILER``
      - Headers and running chunk signatures
      - Each chunk has a signature
    * - yes
      - yes
      - no
      - ``STREAMING-AWS4-HMAC-SHA256-PAYLOAD-TRAILER``
      - Headers and running chunk signatures
      - Each chunk has a signature. Unsigned streaming requires TLS.
    * - no
      - yes
      - any
      - ``UNSIGNED-PAYLOAD``
      - Headers only
      - Not chunked
    * - no
      - no
      - any
      - The payload hash
      - Headers and the full payload hash
      - Not chunked

When the operation has the ``unsignedPayload`` trait, the client MUST NOT read
the payload to compute the signature. For ``sigv4`` and ``sigv4a``, the payload
hash in the signature is the string ``UNSIGNED-PAYLOAD``.

When the stream has the ``awsChunked`` trait and the operation has the
``unsignedPayload`` trait, the client MUST set ``x-amz-content-sha256`` to
``STREAMING-UNSIGNED-PAYLOAD-TRAILER``, if the service supports unsigned
streaming over TLS and the request uses TLS. Otherwise the client MUST set
``x-amz-content-sha256`` to ``STREAMING-AWS4-HMAC-SHA256-PAYLOAD-TRAILER``.

When the stream has the ``awsChunked`` trait and the operation does not have
the ``unsignedPayload`` trait, the client MUST NOT read the payload as part of
the header signature calculation. The client computes the payload signature
while it constructs the chunks.

Chunk signatures
----------------

A request has chunk signatures if and only if ``x-amz-content-sha256`` is
``STREAMING-AWS4-HMAC-SHA256-PAYLOAD-TRAILER``. In that case, each chunk MUST
carry a ``chunk-signature`` extension that holds the running Signature Version 4
signature.

The client MUST seed the chunk signature with a Signature Version 4 signature
over the headers and query parameters, without the body. Each chunk that the
client processes MUST update the signature with the data streamed in the chunk.

The Signature Version 4 streaming specification lets a chunk carry its own date.
AWS S3 currently supports only the date of the header signature, so the
timestamp in the string-to-sign of every chunk MUST be fixed and equal to the
request timestamp.


Retrying streaming requests
===========================

A client's ability to retry a request with a streaming body depends on whether
the stream is seekable.

* If the request body stream is seekable, the client MUST seek the stream to
  its original position before it retries.
* If the stream is not seekable, the client MUST NOT retry the request after any
  data was read from the stream. The client MUST return the original error to
  the caller. If no data was read from a non-seekable stream, for example when
  the failure happened before transmission began, the client MAY retry.

A client MUST NOT reuse a checksum that it computed from a partially consumed
stream when it retries. A client MUST reuse a checksum only if it computed the
checksum from a fully consumed stream.

.. list-table::
    :header-rows: 1
    :widths: 20 20 30 30

    * - Stream
      - Consumption
      - Failure
      - Behavior
    * - Seekable
      - Fully consumed
      - The server returns a retryable error after the client sent all data.
      - Seek to the original position, reuse the checksum, retry.
    * - Seekable
      - Partially consumed
      - A network failure occurs during the transfer.
      - Seek to the original position, recompute the checksum from the full
        stream, retry with the full content.
    * - Seekable
      - Unconsumed
      - A retryable error occurs before any data is sent.
      - Seek to the original position and retry.
    * - Not seekable
      - Partially consumed
      - A network failure occurs during the transfer.
      - Do not retry. Return the original error.
    * - Not seekable
      - Fully consumed
      - The server returns a retryable error after the client sent all data.
      - Do not retry. Return the original error.
    * - Not seekable
      - Unconsumed
      - A retryable error occurs before any data is read.
      - The client MAY retry.


Receiving data streams
======================

An operation can model a streaming response:

.. code-block:: smithy

    @http(method: "GET", uri: "/streaming-operation")
    operation StreamingOperation {
        input := {}
        output := {
            @httpPayload
            output: StreamingBlob = ""
        }
    }

    @streaming
    blob StreamingBlob

When a client validates a response checksum as described for the
:ref:`httpChecksum trait <aws.protocols#httpChecksum-trait_behavior>` and the
response has a checksum header, the client MUST validate the checksum of the
streamed body as the caller reads it. If the content does not match the
checksum, the client MUST fail. The client SHOULD raise the error when the
caller reads the stream.


Receiving aws-chunked responses
===============================

The ``awsChunked`` trait on the output blob of an operation indicates that the
response body can be ``aws-chunked`` encoded. The client MUST decode it and MUST
NOT expose any of the encoding to the caller.

When to decode
--------------

Decoding applies only to an operation whose output blob has the ``awsChunked``
trait. For such an operation, a client MUST decode the response body when both
of the following are true:

* The response has a ``Content-Encoding`` header.
* ``aws-chunked`` is the last value in the comma-separated ``Content-Encoding``
  list.

If ``aws-chunked`` appears in ``Content-Encoding`` but is not the last value,
the response is malformed and the client MUST raise a deserialization error.

For an operation whose output blob does not have the ``awsChunked`` trait, the
client MUST NOT decode any ``Content-Encoding`` value and delivers the body to
the caller as it is.

When the trait is present, ``aws-chunked`` in ``Content-Encoding`` is the only
runtime trigger for decoding. It does not depend on any other response header,
such as ``x-amz-decoded-content-length`` or ``x-amz-trailer``.

Response headers
----------------

The following headers matter when a client decodes an ``aws-chunked`` response.

``Content-Encoding``
    Has ``aws-chunked`` as its last value. Earlier values, such as ``gzip``, are
    encodings that the caller applied at upload time. A client MUST NOT decode
    them.

``x-amz-decoded-content-length``
    The size of the data after decoding. The header MUST be present when
    ``aws-chunked`` is used. A client MUST:

    * Raise a deserialization error if the header is absent and ``aws-chunked``
      is in ``Content-Encoding``.
    * Use the value for progress reporting.
    * Verify that the total number of decoded bytes equals the value. A
      mismatch indicates a truncated or corrupt response.

``Content-Length``
    The encoded size: framing, data and trailer.

``x-amz-trailer``
    A comma-separated list of the names of trailing headers. If a trailing
    header is present, its name MUST be listed in ``x-amz-trailer``, and the
    client MUST raise a deserialization error otherwise.

Header rewrite
--------------

An ``aws-chunked`` response carries headers that describe how the transfer is
framed, not the object. If they stay in place they expose the framing to the
caller and contradict the decoded body. For example, ``Content-Length`` would
report the framed size of a body that the client already decoded.

A client MUST rewrite the headers as follows:

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Header
      - Rewrite
    * - ``Content-Length``
      - Replace the value with the value of ``x-amz-decoded-content-length``, so
        that it reports the decoded body size.
    * - ``Content-Encoding``
      - Remove the ``aws-chunked`` value. If it was the only value, remove the
        header. Leave any other values unchanged.
    * - ``x-amz-decoded-content-length``
      - Remove. ``Content-Length`` now carries the value.
    * - ``x-amz-trailer``
      - Remove. The client consumed the trailers that it names, and their
        values are available through response metadata.

The client MUST apply every rewrite together at a single point, before the
response is observable to any caller code, so that every stage visible to the
caller sees the same headers. The client MUST NOT spread the rewrites across
later stages. No interceptor that can modify the response may run before the
rewrite. Read-only observers that run before the rewrite, such as a
``readAfterTransmit`` hook, see the raw response with the framing headers,
because observing the response as received is their purpose.

Order of response processing
----------------------------

A client that supports middleware or interceptors SHOULD decode the stream,
extract trailers and validate checksums in middleware or interceptors. If the
client implements these steps as middleware or interceptors, callers MUST NOT be
able to reorder or remove them. The client MUST process the response in this
order:

1. Strip ``Transfer-Encoding: chunked``. This hop-by-hop framing is mostly
   handled by the HTTP client library.
2. If ``Content-Encoding`` has ``aws-chunked`` as its last value, start the
   decoder. This end-to-end encoding is decoded by the client.
3. Rewrite the response headers as described in `Header rewrite`_.
4. Decode the body as data arrives and extract the trailers when they arrive.
5. Compute all checksums over the decoded data.

A client that implements interceptors MUST perform the decoding in the hook that
modifies the response before deserialization (``modifyBeforeDeserialization``
or the equivalent hook). The client MUST register the decoding as an internal
interceptor with the highest priority, so that it runs before any
caller-registered interceptor at that hook can observe or modify the response
body. Interceptors that run after it, such as a ``readBeforeDeserialization``
hook, see the decoded bytes and the rewritten headers.

A client that does not implement middleware or interceptors SHOULD NOT put this
logic in its HTTP client logic. It SHOULD implement the logic as a separate
stage in the response processing pipeline that cannot be removed and that runs
before any response handling that the caller can observe.

Decoding
--------

When a client decodes the body it MUST parse the chunk extension, the optional
``;``-delimited parameters after the chunk size, and it MUST ignore the value.
The client MUST NOT assume anything about the content of an extension, for
forward compatibility.

When decoding completes, the trailer key-value pairs are available. A client
MUST provide an internal mechanism that passes the trailer values to later
response processing stages, such as checksum validation and population of
response fields. A client SHOULD expose the trailer values to callers through a
response metadata mechanism.

A decoder MUST produce the same body and trailers for the following inputs. In
the table, ``\r\n`` is a literal CRLF.

.. list-table::
    :header-rows: 1
    :widths: 25 45 15 15

    * - Case
      - Encoded input
      - Body
      - Trailers
    * - Single chunk with trailer
      - ``5\r\nhello\r\n0\r\ntrailer-key:abc123==\r\n\r\n``
      - ``hello``
      - ``trailer-key`` = ``abc123==``
    * - Multiple chunks with trailer
      - ``5\r\nhello\r\n6\r\n world\r\n0\r\ntrailer-key:AAAA==\r\n\r\n``
      - ``hello world``
      - ``trailer-key`` = ``AAAA==``
    * - Chunk data containing CRLF
      - ``5\r\na\r\nbc\r\n0\r\n\r\n``
      - ``a\r\nbc``. The embedded CRLF is data, not a boundary.
      - None
    * - Trailer value surrounded by whitespace
      - ``3\r\nfoo\r\n0\r\ntrailer-key:  abc123==  \r\n\r\n``
      - ``foo``
      - ``trailer-key`` = ``abc123==`` (trimmed)
    * - Chunk extensions
      - ``5;chunk-signature=abc;date=20260101\r\nhello\r\n0;chunk-signature=def\r\ntrailer-key:xyz==\r\n\r\n``
      - ``hello``
      - ``trailer-key`` = ``xyz==``
    * - Multiple trailers
      - ``5\r\nhello\r\n0\r\nfirst-trailer:value1\r\nsecond-trailer:value2\r\n\r\n``
      - ``hello``
      - ``first-trailer`` = ``value1`` and ``second-trailer`` = ``value2``, in order
    * - Zero-length content
      - ``0\r\ntrailer-key:abc==\r\n\r\n``
      - Empty
      - ``trailer-key`` = ``abc==``
    * - No trailer
      - ``5\r\nhello\r\n0\r\n\r\n``
      - ``hello``
      - None

A decoder MUST fail on each of the following inputs:

.. list-table::
    :header-rows: 1
    :widths: 35 40 25

    * - Case
      - Encoded input
      - Error
    * - Invalid hex in the chunk size
      - ``ZZ\r\n``
      - Parse error
    * - Missing CRLF after chunk data
      - ``3\r\nfooX``
      - Parse error
    * - Trailer without a colon separator
      - ``0\r\nnot-a-valid-trailer\r\n``
      - Parse error
    * - Data after the terminal chunk and trailer
      - ``3\r\nfoo\r\n0\r\ntrailer-key:abc==\r\n\r\nextra garbage``
      - Parse error
    * - Decoded length differs from ``x-amz-decoded-content-length`` (expected 100, actual 5)
      - ``5\r\nhello\r\n0\r\ntrailer-key:abc==\r\n\r\n``
      - Truncation or corruption error
    * - Multiple zero-size chunks
      - ``0\r\n0\r\n\r\n``
      - Parse error

A decoder MUST give the same result when it receives the input one byte at a
time as when it receives the whole input at once. Decoding one byte per call
exercises every internal state boundary, such as the middle of a hex size, of a
CRLF, of chunk data and of a trailer. When a response has both
``Transfer-Encoding: chunked`` and ``Content-Encoding: aws-chunked``, the HTTP
client strips the transfer framing first and the client decodes the resulting
``aws-chunked`` body. The decoded body and trailers MUST match the result for a
response that does not have ``Transfer-Encoding: chunked``.


.. _RFC 9112 section 7.1: https://datatracker.ietf.org/doc/html/rfc9112#section-7.1
.. _RFC 7694: https://datatracker.ietf.org/doc/html/rfc7694

Test cases
==========

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `streaming-aws-chunked-response-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/streaming-aws-chunked-response-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/streaming-aws-chunked-response-tests.schema.json>`__:
  Cases for decoding aws-chunked response bodies: valid encodings, malformed
  encodings, byte-at-a-time delivery and layering with Transfer-Encoding:
  chunked. 23 tests.
* `streaming-request-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/streaming-request-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/streaming-request-tests.schema.json>`__:
  Cases for sending data streams: length headers, aws-chunked and gzip encoding,
  transfer encoding, chunk sizes, payload signing and stream retries. 38 tests.
