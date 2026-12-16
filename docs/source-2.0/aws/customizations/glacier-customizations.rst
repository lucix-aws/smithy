.. _aws-glacier-customizations:

=============================
Amazon Glacier Customizations
=============================

.. _aws-glacier-customizations-services:

Services
========

+---------+----------------------------------------------------------------------------------------------------+
| SDK ID  | Service shape ID                                                                                   |
+=========+====================================================================================================+
| Glacier | `com.amazonaws.glacier#Glacier <https://github.com/aws/api-models-aws/tree/main/models/glacier>`__ |
+---------+----------------------------------------------------------------------------------------------------+

.. region-begin: aws-glacier-customizations-service-customizations-backfill

.. _aws-glacier-customizations-x-amz-glacier-version-header:

X-Amz-Glacier-Version header
============================

Customization ID: ``aws.glacier.apiVersionHeader``

A client for Amazon Glacier MUST set the ``X-Amz-Glacier-Version`` header to the
value of the service shape's ``version`` property for all requests. No generic
rule sends the service version in a header.

Protocol test: ``GlacierVersionHeader``.

.. _aws-glacier-customizations-default-value-for-accountid:

Default value for accountId
===========================

Customization ID: ``aws.glacier.defaultAccountId``

Many operations in Amazon Glacier have an ``accountId`` member that is bound to
the URI. Customers can specify the string "-" to indicate that the account
making the request should be used. Since this is what customers usually want,
clients SHOULD set this value by default. The model marks the member
``@required`` and gives it no default.

Protocol test: ``GlacierAccountId``.

.. _aws-glacier-customizations-default-checksum-generation:

Default checksum generation
===========================

Customization ID: ``aws.glacier.treeHash``

When uploading an archive as part of the
`UploadArchive <https://docs.aws.amazon.com/amazonglacier/latest/dev/api-archive-post.html>`__
or
`UploadMultipartPart <https://docs.aws.amazon.com/amazonglacier/latest/dev/api-upload-part.html>`__
operations, the ``X-Amz-Content-Sha256`` and ``X-Amz-Sha256-Tree-Hash`` headers
MUST be set. Since the logic for computing these headers is static, clients
SHOULD populate them by default. See `computing
checksums <https://docs.aws.amazon.com/amazonglacier/latest/dev/checksum-calculations.html>`__
for details on how to calculate the values for these headers. The model binds
``X-Amz-Sha256-Tree-Hash`` to the optional ``checksum`` input member and does
not model ``X-Amz-Content-Sha256``.

Protocol tests: ``GlacierChecksums``, ``GlacierMultipartChecksums``.

.. region-end: aws-glacier-customizations-service-customizations-backfill
