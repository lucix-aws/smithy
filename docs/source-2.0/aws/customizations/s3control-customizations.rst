.. _aws-s3control-customizations:

=============================
AWS S3 Control Customizations
=============================

.. _aws-s3control-customizations-services:

Services
========

+------------+------------------------------------------------------------------------------------------------------------------------------+
| SDK ID     | Service shape ID                                                                                                             |
+============+==============================================================================================================================+
| S3 Control | `com.amazonaws.s3control#AWSS3ControlServiceV20180820 <https://github.com/aws/api-models-aws/tree/main/models/s3-control>`__ |
+------------+------------------------------------------------------------------------------------------------------------------------------+

.. region-begin: aws-s3control-customizations-s3-control-service-customizations

.. _aws-s3control-customizations-content-sha-256-header:

Content SHA-256 header
======================

Customization ID: ``aws.s3control.contentSha256Header``

S3 Control service only supports the
`s3v4 <https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-authenticating-requests.html>`__
request signer. The ``s3v4`` signer is the same as the `sig
v4 <https://docs.aws.amazon.com/general/latest/gr/sigv4_signing.html>`__ signer
with the exception that the canonical string's URI is not double encoded. This
means the request signer used by the S3 Control client is the same v4 signer
used by the S3 client. AWS SDKs must also include the ``X-Amz-Content-Sha256``
header in S3 Control API request signatures. The ``X-Amz-Content-Sha256`` header
is a required component of the ``s3v4`` signature. The generic
``aws.auth#sigv4`` signing rules do not add this header.

.. _aws-s3control-customizations-request-ids:

Request IDs
===========

Customization ID: ``aws.s3control.requestIds``

Like the S3 service the S3 Control service's HTTP responses include the
``X-Amz-Request-Id`` and ``X-Amz-Id-2`` headers. These two header values exactly
match those of the exception message fields ``RequestId`` and ``HostId``.

AWS SDKs must provide customer's with access to the request ID and host ID
values. For simplicity, the AWS SDK should use the value from the
``X-Amz-Request-Id`` header since it is present in all HTTP responses. The XML
version of the values are only available from exception messages.

.. region-end: aws-s3control-customizations-s3-control-service-customizations
