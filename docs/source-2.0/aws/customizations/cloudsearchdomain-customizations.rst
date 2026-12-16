.. _aws-cloudsearchdomain-customizations:

=====================================
AWS CloudSearch Domain Customizations
=====================================

.. _aws-cloudsearchdomain-customizations-services:

Services
========

+--------------------+---------------------------------------------------------------------------------------------------------------------------------------+
| SDK ID             | Service shape ID                                                                                                                      |
+====================+=======================================================================================================================================+
| CloudSearch Domain | `com.amazonaws.cloudsearchdomain#AmazonCloudSearch2013 <https://github.com/aws/api-models-aws/tree/main/models/cloudsearch-domain>`__ |
+--------------------+---------------------------------------------------------------------------------------------------------------------------------------+

.. region-begin: aws-cloudsearchdomain-customizations-service-customizations-backfill

.. _aws-cloudsearchdomain-customizations-search-as-post:

Search as POST
==============

Customization ID: ``aws.cloudsearchdomain.searchPost``

``Search`` is modeled as ``GET /2013-01-01/search?format=sdk&pretty=true`` with
every input member bound to a query parameter. CloudSearch rejects a ``GET``
search request larger than 8,190 bytes, and accepts the same parameters in a
``POST`` body.

A client **SHOULD** send ``Search`` as follows:

- The method is ``POST`` and the path is ``/2013-01-01/search``, with no query
  string.
- The body is the query parameters that the ``restJson1`` serializer would have
  sent, including ``format=sdk`` and ``pretty=true`` from the ``uri``, encoded
  as ``application/x-www-form-urlencoded``.
- The ``Content-Type`` header is ``application/x-www-form-urlencoded``.

The client **MUST** make this change before it signs the request, so that the
signature covers the ``POST`` method, the empty query string and the body. Other
operations, including ``Suggest``, **MUST NOT** be changed.

Without this customization, ``Search`` is sent as
``GET /2013-01-01/search?format=sdk&pretty=true&q=...``, and fails when the
request is larger than 8,190 bytes.

Test cases: ``cloudsearchdomain-search-post`` suite.

.. region-end: aws-cloudsearchdomain-customizations-service-customizations-backfill

Test cases
==========

The behavior on this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `cloudsearchdomain-search-post-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/cloudsearchdomain-search-post-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/cloudsearchdomain-search-post-tests.schema.json>`__:
  How a client sends CloudSearch Domain Search and Suggest requests. 3 tests.
