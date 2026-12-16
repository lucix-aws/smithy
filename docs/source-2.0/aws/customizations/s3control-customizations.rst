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

.. region-begin: aws-s3control-customizations-service-customizations-backfill

.. _aws-s3control-customizations-account-id-host-prefix:

Account ID host prefix
======================

Customization ID: ``aws.s3control.accountIdHostPrefix``

Most S3 Control operations have the ``@endpoint`` trait with the host prefix
``{AccountId}.``. The S3 Control endpoint rule set puts the account ID in the
host itself: it adds it when ``RequiresAccountId`` is ``true`` and ``AccountId``
is set, and leaves it out for Outposts, S3 Express and ARN-routed requests.

A client that resolves S3 Control endpoints with the S3 Control endpoint rule
set **MUST NOT** apply the ``{AccountId}.`` host prefix of any S3 Control
operation, whatever host the rule set resolves. The client **MUST** still
serialize ``AccountId`` to its ``x-amz-account-id`` header, and **MUST** still
bind it to the ``AccountId`` endpoint parameter. A client **MAY** do this by
removing the ``@endpoint`` trait from these operations when it loads the model.
Other host prefixes, such as ``{RequestRoute}.`` of the S3
``WriteGetObjectResponse`` operation, are still applied after endpoint
resolution.

Without this customization, the client prefixes the resolved host with the
account ID, which gives
``123456789012.123456789012.s3-control.us-west-2.amazonaws.com``, or
``123456789012.s3-outposts.us-west-2.amazonaws.com`` for an Outposts access
point.

Test cases: ``s3control-account-id-host-prefix`` suite.

.. region-end: aws-s3control-customizations-service-customizations-backfill

Test cases
==========

The behavior on this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `s3control-account-id-host-prefix-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3control-account-id-host-prefix-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3control-account-id-host-prefix-tests.schema.json>`__:
  S3 Control request hosts, which the endpoint rule set builds without the {AccountId}. 5 tests.
