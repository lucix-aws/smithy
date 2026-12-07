======================
AWS SQS Customizations
======================

.. _sqs-message-checksum-validation:

--------------------------------
Message body checksum validation
--------------------------------

AWS SQS returns an MD5 digest of each message body it accepts or delivers.
A client SHOULD verify these digests by default so that a message corrupted in
transit is reported to the caller instead of being processed. A client SHOULD
provide a client-level setting to turn the validation off.

The digest is the MD5 of the UTF-8 bytes of the message body, written as a
lower-case hexadecimal string. A client compares it with the value from the
response as an exact string match. The client validates the following
operations after the call succeeds:

.. list-table::
    :header-rows: 1
    :widths: 25 35 40

    * - Operation
      - Body and expected digest
      - Matching rule
    * - ``SendMessage``
      - Input ``MessageBody`` against output ``MD5OfMessageBody``
      - One message.
    * - ``SendMessageBatch``
      - Each input entry's ``MessageBody`` against the ``MD5OfMessageBody`` of
        the entry in ``Successful`` that has the same ``Id``
      - Entries with no counterpart in ``Successful`` are not checked.
    * - ``ReceiveMessage``
      - Each returned message's ``Body`` against its ``MD5OfBody``
      - Every message in ``Messages``.

If either side of a comparison is absent, the client MUST skip that message. If
any digest does not match, the client MUST fail the operation with an error
that identifies the ``MessageId`` of each message that failed. For the batch and
receive operations the error SHOULD report every mismatching message and not
only the first.
