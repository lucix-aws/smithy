.. _aws-sqs-customizations:

======================
AWS SQS Customizations
======================

.. _aws-sqs-customizations-services:

Services
========

+--------+----------------------------------------------------------------------------------------------+
| SDK ID | Service shape ID                                                                             |
+========+==============================================================================================+
| SQS    | `com.amazonaws.sqs#AmazonSQS <https://github.com/aws/api-models-aws/tree/main/models/sqs>`__ |
+--------+----------------------------------------------------------------------------------------------+

.. region-begin: aws-sqs-customizations-service-customizations-backfill

.. _aws-sqs-customizations-message-md5-checksums:

Message MD5 checksums
=====================

Customization ID: ``aws.sqs.md5Checksums``

SQS returns the MD5 digest of message bodies and message attributes. A client
**SHOULD** validate them, and if it does, it **MUST** validate them as follows:

- ``SendMessage``: the MD5 of the UTF-8 bytes of the input ``MessageBody``
  against ``MD5OfMessageBody``. If the input has ``MessageAttributes``, their
  attribute digest against ``MD5OfMessageAttributes``.
- ``SendMessageBatch``: the same for each entry of ``Successful``, compared with
  the request entry that has the same ``Id``.
- ``ReceiveMessage``: for each ``Message``, the MD5 of the UTF-8 bytes of
  ``Body`` against ``MD5OfBody``. If ``MessageAttributes`` is not empty, their
  attribute digest against ``MD5OfMessageAttributes``.

The client skips a comparison when the response does not have the digest member.
Digests are lowercase hexadecimal. A client MAY compare them case-insensitively.

The attribute digest is the MD5 of the following bytes, for each attribute in
ascending byte order of the UTF-8 attribute names:

1. The length of the UTF-8 name as a 4-byte big-endian integer, then the name.
2. The length of the UTF-8 ``DataType`` as a 4-byte big-endian integer, then the
   ``DataType``, including any custom suffix such as ``String.LN``.
3. One transport type byte: ``1`` if the attribute has a ``StringValue``, ``2``
   if it has a ``BinaryValue``.
4. The length of the value as a 4-byte big-endian integer, then the value: the
   UTF-8 bytes of ``StringValue``, or the bytes of ``BinaryValue``.

For example, the attribute ``Name`` of type ``String`` and value ``Bob`` is the
following bytes, and its attribute digest is
``0408bb33aa149494a6a4683d58a7133f``:

::

   00 00 00 04 4e 61 6d 65  00 00 00 06 53 74 72 69 6e 67  01  00 00 00 03 42 6f 62

If a digest does not match, the client **MUST** fail the operation with a
client-side error that names the ``MessageId`` of each message that failed. It
**MUST NOT** retry the request: SQS has already accepted a message that a send
operation returned. A client **SHOULD** provide an option that disables the
validation, for example for environments where MD5 is not available.

Without this customization, the digests are returned to the caller as strings
and not checked.

Test cases: ``sqs-md5-checksums`` suite.

.. region-end: aws-sqs-customizations-service-customizations-backfill

Test cases
==========

The behavior on this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `sqs-md5-checksums-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/sqs-md5-checksums-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/sqs-md5-checksums-tests.schema.json>`__:
  How a client validates the MD5 digests of SQS messages. 10 tests.
