.. _aws-dynamodb-customizations:

===========================
AWS DynamoDB Customizations
===========================

.. _aws-dynamodb-customizations-services:

Services
========

+----------+----------------------------------------------------------------------------------------------------------------+
| SDK ID   | Service shape ID                                                                                               |
+==========+================================================================================================================+
| DynamoDB | `com.amazonaws.dynamodb#DynamoDB_20120810 <https://github.com/aws/api-models-aws/tree/main/models/dynamodb>`__ |
+----------+----------------------------------------------------------------------------------------------------------------+

.. region-begin: aws-dynamodb-customizations-service-customizations-backfill

.. _aws-dynamodb-customizations-response-crc32:

Response CRC32
==============

Customization ID: ``aws.dynamodb.crc32``

DynamoDB sends an ``x-amz-crc32`` header with its responses. Its value is the
CRC-32 of the response body (the IEEE 802.3 polynomial, as computed by zlib
``crc32``), as an unsigned 32-bit decimal integer.

When a response has an ``x-amz-crc32`` header, a client **MUST** compute the
CRC-32 of the response body as received, before any content decoding, and
compare it with the header value:

- If they differ, the client **MUST** fail the attempt with a client-side error
  that the retry strategy treats as a transient error, so the request is
  retried. If no attempts remain, the client **MUST** return that error to the
  caller.
- If the response has no ``x-amz-crc32`` header, the client **MUST NOT**
  validate it.
- If the header value is not an unsigned 32-bit decimal integer, the client
  **SHOULD** skip the validation.

Unless the caller has enabled compressed responses, the client **SHOULD** send
``Accept-Encoding: identity``, so that the HTTP stack does not decode the body
before the client computes its CRC-32. A client **MAY** provide an option that
disables this validation.

Without this customization, the ``x-amz-crc32`` header is ignored.

Test cases: ``dynamodb-crc32`` suite.

.. region-end: aws-dynamodb-customizations-service-customizations-backfill

Test cases
==========

The behavior on this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `dynamodb-crc32-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/dynamodb-crc32-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/dynamodb-crc32-tests.schema.json>`__:
  How a client validates the x-amz-crc32 header of DynamoDB responses. 10 tests.
