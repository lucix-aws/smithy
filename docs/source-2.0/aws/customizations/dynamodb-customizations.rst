===========================
AWS DynamoDB Customizations
===========================

.. _dynamodb-response-checksum-validation:

---------------------------------
Response body checksum validation
---------------------------------

AWS DynamoDB includes an ``X-Amz-Crc32`` header in its responses. The value
is the CRC32 (IEEE polynomial) checksum of the response body, written as an
unsigned decimal integer. A client SHOULD validate this checksum for every
operation by default and SHOULD provide a client-level setting to turn the
validation off.

- If the header is absent, the client MUST NOT perform validation.
- If the header is present but cannot be parsed as an unsigned 32-bit integer,
  the client MUST fail the operation with a deserialization error.
- Otherwise the client MUST compute the CRC32 of the body bytes and compare it
  with the header value. A mismatch MUST be reported as an error, and a client
  that implements retries SHOULD treat the error as retryable, because the most
  likely cause is corruption in transit.

The checksum covers the body exactly as DynamoDB sent it. If the client asks for
a compressed response with ``Accept-Encoding: gzip``, the checksum is computed
over the compressed bytes, so the client MUST verify the checksum before it
decodes the content. A client whose HTTP stack decodes compressed bodies
automatically and does not expose the encoded bytes SHOULD send
``Accept-Encoding: identity`` unless the caller enables compressed responses.

A client MAY verify the checksum while the body is being read. In that case the
mismatch is reported on the read that reaches the end of the body.
