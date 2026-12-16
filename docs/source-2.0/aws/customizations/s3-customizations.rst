========================
Amazon S3 Customizations
========================

.. _aws-s3-customizations-services:

Services
========

+--------+-------------------------------------------------------------------------------------------+
| SDK ID | Service shape ID                                                                          |
+========+===========================================================================================+
| S3     | `com.amazonaws.s3#AmazonS3 <https://github.com/aws/api-models-aws/tree/main/models/s3>`__ |
+--------+-------------------------------------------------------------------------------------------+

S3 Traits
=========

``aws.customizations#s3UnwrappedXmlOutput`` trait
-------------------------------------------------

Summary
    Indicates the response body from S3 is not wrapped in the :ref:`aws-restxml-protocol` operation-level XML node.

Trait selector
    ``operation``

Value type
    Annotation trait

Consider the following *abridged* model of S3's ``GetBucketLocation`` operation:

.. code-block:: smithy

    $version: "2"

    use aws.customizations#s3UnwrappedXmlOutput

    @http(uri: "/GetBucketLocation", method: "GET")
    @s3UnwrappedXmlOutput
    operation GetBucketLocation {
        input: GetBucketLocationInput
        output: GetBucketLocationOutput
    }

    @output
    @xmlName("LocationConstraint")
    structure GetBucketLocationOutput {
        LocationConstraint: BucketLocationConstraint
    }

    enum BucketLocationConstraint {
        us_west_2 = "us-west-2"
    }

Since this operation is modeled with ``@s3UnwrappedXmlOutput``,
an Amazon S3 client should expect the response from S3 to be unwrapped as shown below:

.. code-block:: xml

    <LocationConstraint xmlns="http://s3.amazonaws.com/doc/2006-03-01/">us-west-2</LocationConstraint>

Without ``@s3UnwrappedXmlOutput`` on the operation, the response would be expected to be
wrapped with the :ref:`aws-restxml-protocol` operation-level XML node:

.. code-block:: xml

    <LocationConstraint xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <LocationConstraint>us-west-2</LocationConstraint>
    </LocationConstraint>

A client for Amazon S3 MUST understand the ``@s3UnwrappedXmlOutput`` trait
in order to properly handle the output for the ``GetBucketLocation`` operation.

.. region-begin: aws-customizations-s3-customizations-service-customizations-backfill

Bucket path stripping
=====================

Customization ID: ``aws.s3.bucketPathStripping``

S3 models ``Bucket`` as an ``@httpLabel`` in the path of most of its operations,
and also binds it to the ``Bucket`` endpoint parameter with ``@contextParam``.
When ``Bucket`` is set, every endpoint that the S3 endpoint rule set returns
already places the bucket: in the host
(``https://mybucket.s3.us-west-2.amazonaws.com``), in the endpoint path for
path-style addressing (``https://s3.us-west-2.amazonaws.com/mybucket``), or in a
host derived from an access point or Outposts ARN.

A client that resolves S3 endpoints with the S3 endpoint rule set **MUST**
remove the ``{Bucket}`` label from the ``uri`` of an operation's ``@http`` trait
when all of the following hold:

- The input ``Bucket`` member has both ``@httpLabel`` and ``@contextParam``.
- ``{Bucket}`` is the first segment of the ``uri``.

The leftover ``/`` is removed as follows:

- ``/{Bucket}`` becomes ``/``.
- ``/{Bucket}/etc`` becomes ``/etc``.
- ``/{Bucket}?query`` becomes ``/?query``.

The client **MUST** still treat ``Bucket`` as a required input member, and
**MUST** still bind it to the ``Bucket`` endpoint parameter. The decision
depends only on the model, not on the resolved endpoint.

The client joins the request path to the path of the resolved endpoint. A
request path of ``/`` adds nothing to the endpoint path
(``https://s3.us-west-2.amazonaws.com/mybucket`` stays ``/mybucket``), and any
other request path is joined with one ``/`` (``/mybucket`` and ``/key`` give
``/mybucket/key``).

If a client sends an S3 request to an endpoint that it did not resolve with the
rule set, it **MUST NOT** remove the label.

Without this customization, the bucket is in the path as well as in the
endpoint: ``PutObject`` to bucket ``photos`` with key ``a.jpg`` sends
``PUT /photos/a.jpg`` to ``photos.s3.us-west-2.amazonaws.com``, which writes the
key ``photos/a.jpg``.

Protocol tests: ``S3DefaultAddressing``, ``S3VirtualHostAddressing``,
``S3PathAddressing``, ``S3VirtualHostDualstackAddressing``,
``S3VirtualHostAccelerateAddressing``,
``S3VirtualHostDualstackAccelerateAddressing``,
``S3OperationAddressingPreferred``, ``S3EscapePathObjectKeyInUriLabel``. Test
cases: ``s3-bucket-path-stripping`` suite.

Region redirects
================

Customization ID: ``aws.s3.regionRedirect``

When a request for a bucket goes to a Region other than the bucket's, S3 rejects
it with a 301 ``PermanentRedirect``, or a 400 error such as
``AuthorizationHeaderMalformed``, and names the bucket's Region in the
``x-amz-bucket-region`` header.

A client **MAY** retry such a request in the bucket's Region. A client that does
**SHOULD** do it only when the caller enables it in the client configuration,
because the request is then signed for, and sent to, a Region that the caller
did not configure. When it is enabled:

- The client **MUST** treat a response as a region redirect when the ``Bucket``
  is not an ARN, the endpoint is not an S3 Express endpoint (an endpoint whose
  ``backend`` property is ``S3Express``), and one of these holds:

  - The status is 301.
  - The status is 307 and the response has an ``x-amz-bucket-region`` header.
  - The status is 400, the error code is ``AuthorizationHeaderMalformed`` or
    ``IllegalLocationConstraintException``, and the response names a Region in
    the ``x-amz-bucket-region`` header or the ``Region`` element of the error.

- The bucket's Region is the value of the ``x-amz-bucket-region`` header, or
  else of the ``Region`` element of the error. If the response has neither, the
  client **MAY** send ``HeadBucket`` for the bucket in the Region that the
  client is configured with, and take the Region from the
  ``x-amz-bucket-region`` header of its response, whether that response is a
  success or an error. If the Region is still unknown, the client **MUST**
  return the original error.
- The client **MUST** resolve the endpoint again with the ``Region`` parameter
  set to the bucket's Region and ``UseGlobalEndpoint`` set to ``false``, sign
  the request again, and send it once more. If that request also fails with a
  region redirect, the client **MUST** return that error.
- The client **MUST NOT** follow the ``Location`` header of the response without
  signing the request again.
- The client **SHOULD** remember the Region of each bucket that it has been
  redirected for, and send later requests for that bucket to that Region. When a
  later redirect names a different Region, the client **MUST** replace the
  remembered Region.

Without this customization, the client returns the 301 or 400 response as an
error.

Test cases: ``s3-region-redirect`` suite.

Expect: 100-continue
====================

Customization ID: ``aws.s3.expectContinue``

A client **SHOULD** send the header ``Expect: 100-continue`` on ``PutObject``
and ``UploadPart`` requests whose payload length is unknown, or at least
2,097,152 bytes (2 MiB). The length compared is the length of the payload before
any ``aws-chunked`` encoding (the ``x-amz-decoded-content-length`` value when
that encoding is used).

- The client **MUST NOT** send the header when the payload is known to be empty.
- The client **MUST NOT** include the ``Expect`` header in the SigV4 signature.
- The client **SHOULD** let the caller change the threshold and turn the header
  off.
- An HTTP client that cannot wait for a ``100 Continue`` response **MAY** omit
  the header.

The header lets S3 reject a request, for example with a redirect or an
authorization error, before the client sends the payload. Without this
customization, no ``Expect`` header is sent, and the client sends the whole
payload before it reads the response.

Test cases: ``s3-expect-continue`` suite.

.. region-end: aws-customizations-s3-customizations-service-customizations-backfill

Test cases
==========

The behavior on this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `s3-bucket-path-stripping-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-bucket-path-stripping-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-bucket-path-stripping-tests.schema.json>`__:
  Request URLs of S3 operations whose Bucket the endpoint rule set places. 5 tests.
* `s3-expect-continue-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-expect-continue-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-expect-continue-tests.schema.json>`__:
  When a client sends Expect: 100-continue on S3 uploads. 11 tests.
* `s3-region-redirect-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-region-redirect-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-region-redirect-tests.schema.json>`__:
  When a client sends an S3 request again in the bucket's Region. 9 tests.

