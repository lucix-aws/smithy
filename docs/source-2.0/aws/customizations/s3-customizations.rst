=====================
AWS S3 Customizations
=====================

S3 Bucket Addressing
====================

Clients for AWS S3 SHOULD expose multiple levels of configuration for bucket
addressing: environment, file, client, and operation. Settings for bucket
addressing should be resolved closest to the operation. Most bucket addressing
configuration settings compose together. The following table is a
non-exhaustive list of combinations showing the expected precedence orders for
the :ref:`s3-bucket-virtual-hosting` settings:

.. list-table::
    :header-rows: 1
    :widths: 20 20 20 20 20

    * - Environment
      - File
      - Client
      - Operation
      - Resolved
    * - virtual-host
      - unset
      - unset
      - unset
      - *virtual-host*
    * - path
      - virtual-host
      - unset
      - unset
      - *virtual-host*
    * - unset
      - unset
      - virtual-host
      - path
      - *path*
    * - path
      - virtual-host
      - unset
      - unset
      - *virtual-host*
    * - unset
      - virtual-host
      - path
      - unset
      - *path*

.. _s3-bucket-virtual-hosting:

S3 Bucket Virtual Hosting
-------------------------

A client for AWS S3 MUST expose the option to use `virtual hosting`_ for
addressing a bucket. Configurations MUST support the default of using virtual
hosting, explicitly configuring virtual hosting, and explicitly configuring the
`path-style requests`_. When set to virtual hosting, clients MUST remove the
bucket name from the request URI and MUST prepend it to the request host. When
set to path-style, clients MUST NOT perform this action and MUST use the
modeled HTTP bindings for the request.

.. list-table::
    :header-rows: 1
    :widths: 20 60 20

    * - Style
      - Host
      - URI
    * - virtual
      - bucketname.s3.us-west-2.amazonaws.com
      - /
    * - path
      - s3.us-west-2.amazonaws.com
      - /bucketname


S3 Dual-Stack Endpoints
-----------------------

A client for AWS S3 MUST expose the option to use `dual-stack endpoints`_
for addressing a bucket. Configurations MUST default this setting to being
disabled. When enabled, the string literal ".dualstack" is placed after S3's
:ref:`service-endpoint-prefix` of "s3" and before the region in the host for
the request. Clients MUST have the :ref:`s3-bucket-virtual-hosting` setting
resolved to "virtual" to enable this setting.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - DualStack Setting
      - Host
    * - Disabled
      - bucketname.s3.us-west-2.amazonaws.com
    * - Enabled
      - bucketname.s3.dualstack.us-west-2.amazonaws.com


S3 Transfer Acceleration Endpoints
----------------------------------

A client for AWS S3 MUST expose the option to use S3 `transfer acceleration`_
for addressing a bucket. Configurations MUST default this setting to being
disabled. When enabled, the string literal "s3-accelerate" MUST replace the
S3's :ref:`service-endpoint-prefix` of "s3" and MUST remove the resolved region
from the host. Clients MUST have the :ref:`s3-bucket-virtual-hosting` setting
resolved to "virtual" to enable this setting.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Transfer Acceleration Setting
      - Host
    * - Disabled
      - bucketname.s3.us-west-2.amazonaws.com
    * - Enabled
      - bucketname.s3-accelerate.us-west-2.amazonaws.com

*TODO: Add the other bucket addressing customizations and more.*


.. _virtual hosting: https://docs.aws.amazon.com/AmazonS3/latest/dev/VirtualHosting.html
.. _path-style requests: https://docs.aws.amazon.com/AmazonS3/latest/dev/VirtualHosting.html#path-style-access
.. _dual-stack endpoints: https://docs.aws.amazon.com/AmazonS3/latest/dev/dual-stack-endpoints.html
.. _transfer acceleration: https://docs.aws.amazon.com/AmazonS3/latest/dev/transfer-acceleration.html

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
an AWS S3 client should expect the response from S3 to be unwrapped as shown below:

.. code-block:: xml

    <LocationConstraint xmlns="http://s3.amazonaws.com/doc/2006-03-01/">us-west-2</LocationConstraint>

Without ``@s3UnwrappedXmlOutput`` on the operation, the response would be expected to be
wrapped with the :ref:`aws-restxml-protocol` operation-level XML node:

.. code-block:: xml

    <LocationConstraint xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
        <LocationConstraint>us-west-2</LocationConstraint>
    </LocationConstraint>

A client for AWS S3 MUST understand the ``@s3UnwrappedXmlOutput`` trait
in order to properly handle the output for the ``GetBucketLocation`` operation.


S3 Express One Zone
===================

Clients for AWS S3 MUST support directory buckets (S3 Express One Zone) with
the same client they use for general purpose buckets. The bucket name is the
only part of a request that distinguishes the two bucket types, so a client MUST
rely on the service's endpoint rule set to tell them apart. The S3 Control
client has no S3 Express customizations.

Endpoint resolution
-------------------

For a directory bucket, the rule set returns an endpoint, an endpoint property
named ``backend`` with the value ``S3Express``, and an auth scheme. The model
marks control plane operations such as ``CreateBucket`` and
``ListDirectoryBuckets`` with the ``UseS3ExpressControlEndpoint`` static context
parameter, and the rule set uses it to choose the plane:

.. list-table::
    :header-rows: 1
    :widths: 30 40 30

    * - Operations
      - Endpoint
      - Auth scheme
    * - Data plane, such as ``GetObject`` and ``PutObject``
      - Zonal endpoint of the form ``{bucket}.s3express-{zone-id}.{region}.amazonaws.com``
      - ``sigv4-s3express``
    * - Control plane, such as ``CreateBucket``
      - ``s3express-control.{region}.amazonaws.com``
      - ``sigv4``

A client MUST resolve the endpoint before it applies any default described in
this section, because the checksum defaults depend on ``backend``. A client MUST
apply S3 Express behavior only when ``backend`` is ``S3Express``.

The rule set returns ``sigv4`` instead of ``sigv4-s3express`` for data plane
operations when session authentication is disabled. The model also sets
``DisableS3ExpressSessionAuth`` to ``true`` for ``CreateSession``, so that
operation always resolves to ``sigv4``. A client MUST treat a request that
resolves to ``sigv4`` as ordinary SigV4, whatever the value of ``backend``.

Clients SHOULD record the ``S3_EXPRESS_BUCKET`` business metric (see
:ref:`aws-client-customizations-user-agent`) for requests that use S3 Express session
credentials.

Clients are not required to accept ARNs for directory buckets or their access
points, and SHOULD keep their existing ARN behavior. A client MAY reject such
an ARN during validation or send the request and rely on the service error.

Session authentication
----------------------

Session authentication is enabled by default. The S3 endpoint rule set exposes
the boolean client context parameter ``DisableS3ExpressSessionAuth``, which a
client MUST let customers set through the following sources. A client MUST
accept only ``true`` and ``false`` and MUST fail on any other value. The
sources are listed from highest to lowest precedence:

#. the ``disableS3ExpressSessionAuth`` client option,
#. the ``AWS_S3_DISABLE_EXPRESS_SESSION_AUTH`` environment variable,
#. the ``s3_disable_express_session_auth`` shared config setting.

A client MUST pass the resolved value to endpoint resolution and let the rule
set choose the auth scheme.

When the auth scheme is ``sigv4-s3express``, the client MUST first obtain
session credentials for the bucket by calling the S3 ``CreateSession``
operation, signed with SigV4 and the client's configured credentials. The
response contains an access key ID, a secret access key, an opaque session
token, and an expiration. A client MUST NOT interpret the session token. If the
request carries credentials that override the client's credentials, the client
MUST use those credentials to call ``CreateSession``. Session credentials are
specific to S3 and a client MUST NOT use them for other services.

A client that lets customers replace its credentials provider MUST also let
them replace the component that obtains S3 Express session credentials, through
a separate configuration option. Other clients MAY offer this option. A client
that has not been given a replacement MUST create the default component, which
caches credentials as described below, when the client is constructed.

Caching session credentials
---------------------------

A client MUST cache session credentials. They are short-lived and every data
plane request to the bucket needs them. The cache key
MUST include the bucket name, since the credentials are specific to a bucket.
If the client supports per-request credentials, the key MUST also include the
access key ID and secret access key of the credentials used to call
``CreateSession``, so that one caller's session cannot be used by another. A
client SHOULD NOT store those two values in the key as plain text, for example
by using an HMAC of them under a random key generated when the cache is
created.

The cache MUST provide a way to refresh credentials before they expire. A
client SHOULD refresh asynchronously and MAY refresh synchronously where the
language does not allow it. The cache MUST remove expired credentials
automatically. A client that refreshes in the background can remove an entry
that was not used since its last refresh. A client that does not can prune the
cache at fixed points, for example when it reads another entry. A client SHOULD
bound the cache with a least-recently-used policy and a size large enough for
typical workloads (on the order of 100 buckets), and SHOULD NOT expose cache
tuning options. Customers who need other behavior disable session
authentication or replace the component that obtains credentials.

Signing
-------

A request that uses session credentials is signed like any other S3 request
(see :ref:`aws.auth#sigv4-trait`) with the following differences. The client MUST
add the session token in the ``x-amz-s3session-token`` header before signing,
and it MUST sign with the access key ID and secret access key from the session
credentials. The client MUST NOT send the ``X-Amz-Security-Token`` header.
Signing uses the region the client was configured with, even though the
endpoint is zonal. A client SHOULD NOT follow redirects for these requests.

Every presigned URL operation that the client offers MUST support S3 Express.
Presigned URLs use the endpoint and auth scheme from endpoint resolution in the
same way. When the scheme is ``sigv4-s3express``, the session token is carried
as the ``X-Amz-S3session-Token`` query parameter and the URL MUST NOT contain
``X-Amz-Security-Token``. The lifetime of the URL is the shorter of the
requested expiration and the expiration of the session credentials.

Checksum defaults
-----------------

Directory buckets do not support MD5. When ``backend`` is ``S3Express``, a
client MUST compute a CRC32 checksum wherever it would compute an MD5 checksum
for a general purpose bucket, that is, for operations that require a checksum
and for any operation where the client's own defaults compute one. A client
option that turns on client-side checksum computation for an operation MUST
compute CRC32 for a directory bucket, unless the option is specifically for MD5.
The exception is ``UploadPart``, for which the client MUST NOT compute a
checksum by default. A client that computes MD5 for an operation without
sending it, in order to compare it with the response, SHOULD instead send a
flexible checksum in the trailer. A transfer manager (see
:ref:`aws-client-libraries-s3-transfer-manager`) that computes MD5 by default for
general purpose buckets MUST compute CRC32 for directory buckets.

Control plane operations do not support streaming request bodies. A client that
streams the body of an operation such as ``PutBucketPolicy`` MUST disable
streaming for that operation.

Clients MUST NOT otherwise check which features a directory bucket supports. The
service returns an error for an unsupported feature.


S3 Multi-Region Access Points
=============================

Multi-Region Access Points (MRAPs) are optional functionality. A client
addresses one by passing an MRAP ARN, which has an empty region, in the
``Bucket`` member:

.. code-block:: none

    arn:aws:s3::123456789012:accesspoint/mfzwi23gnjvgw.mrap

The S3 endpoint rule set resolves the ARN to the endpoint
``mfzwi23gnjvgw.mrap.accesspoint.s3-global.amazonaws.com`` and returns the
``sigv4a`` auth scheme with the signing region set ``["*"]``. The rule set also
rejects MRAP ARNs when the client is configured for FIPS, dual-stack, S3
Transfer Acceleration, or path-style addressing, and when the ARN is in a
different partition than the client. A client that supports MRAPs MUST
implement SigV4a (see :ref:`aws.auth#sigv4a-trait`), and the rest of this
section covers the behavior that the rule set does not specify. The S3 Control
client has no MRAP customizations.

Disabling MRAPs
---------------

An MRAP request can reach any region without the customer's involvement, so a
client MUST let customers opt out. MRAPs are enabled by default. A client MUST
expose a setting that disables them and pass the resolved value to endpoint
resolution as the built-in described in
:ref:`rules-engine-aws-built-ins-s3-disable-mrap`. The setting is read from the
following sources, listed from highest to lowest precedence:

#. a client configuration option,
#. the ``AWS_S3_DISABLE_MULTIREGION_ACCESS_POINTS`` environment variable,
#. the ``s3_disable_multiregion_access_points`` shared config setting.

A source that is missing or empty defers to the next source. The accepted
values are ``true`` and ``false``, and a client MUST fail on any other value.
When no source sets a value, the default is ``false``. When the setting is
``true``, a request that uses an MRAP ARN fails.

Signing MRAP requests
---------------------

A request to an MRAP MUST be signed with SigV4a, using the signing region set
from the resolved auth scheme, which is ``*``. The client MUST send the region
set in the ``x-amz-region-set`` header:

.. code-block:: none

    x-amz-region-set: *

A presigned URL for an MRAP MUST also use SigV4a. The client MUST add the
``X-Amz-Region-Set=*`` query parameter alongside the other SigV4a query
parameters.


S3 Errors in 200 Responses
==========================

S3 can return an HTTP 200 response whose body is an error. A client for S3
MUST handle this, and a client for any other service MUST NOT. The check applies
to every S3 operation whose output has a structured XML body. It does not apply
to an operation whose output has an ``@httpPayload`` member that is a streaming
blob, a streaming union, or a string. A client MUST derive the list of
operations from the model, using the following selector, and MUST NOT hard-code
it:

.. code-block:: none

    operation :not(:test(
        -[output]-> structure
        > member[trait|httpPayload]
        > :is(
            [trait|streaming],
            string)))

For a 200 response to one of these operations, a client MUST check whether the
root XML element is named ``Error``. That element replaces the root element of
the modeled output. If the root element has another name, the client MUST
continue with regular response handling and MUST NOT apply the rest of this
section. This includes responses that contain an ``Error`` element below the
root, such as the ``DeleteResult`` of ``DeleteObjects`` or the result of an
operation that reports the state of an asynchronous request. Those are modeled
output, not errors.

If the root element is ``Error`` and its ``Code`` child is ``SlowDown`` or
``InternalError``, the client MUST deserialize the document into the error it
would use for a generic 5xx response and handle it as it handles any error,
including retries. A client SHOULD treat any other ``Code`` as an unknown error.
A client that already deserializes other codes into modeled error types SHOULD
NOT restrict that behavior. A client that deserializes into generated error
types SHOULD stay compatible with errors added to the model later.

A client MUST NOT fail the request or crash because the body cannot be parsed as
XML. In that case it continues with normal response handling. A client can avoid
unintended failures by testing whether the start of the body resembles an XML
document before parsing, and by guarding the parse. A client SHOULD NOT parse
the body more than once. A client that uses an XML library for this check MUST
configure it against known XML parsing attacks, including external entity
processing, entity expansion, and oversized payloads.


S3 us-east-1 Regional Endpoint
==============================

A client for S3 that resolves the ``us-east-1`` region to the global endpoint
``s3.amazonaws.com`` by default MUST let customers opt in to the regional
endpoint ``s3.us-east-1.amazonaws.com``. The client maps the setting to the
built-in described in :ref:`rules-engine-aws-built-ins-s3-use-global-endpoint`.
The built-in is ``true`` for the value ``legacy`` and ``false`` for
``regional``. The rule set
applies the built-in only to ``us-east-1``, and the ``aws-global`` region always
resolves to the global endpoint.

The setting is read from the following sources, listed from highest to lowest
precedence:

#. a client configuration option, if the client offers one,
#. the ``AWS_S3_US_EAST_1_REGIONAL_ENDPOINT`` environment variable,
#. the ``s3_us_east_1_regional_endpoint`` shared config setting.

The values are ``legacy`` and ``regional``, compared without regard to case. The
default is ``legacy``. A client that has no legacy behavior to preserve does not
need this setting and always resolves the regional endpoint.

Test cases
==========

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `mrap-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/mrap-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/mrap-tests.schema.json>`__:
  For S3 Multi-Region Access Points: Endpoint resolution, request headers,
  configuration errors and presigned URL query parameters for S3 Multi-Region
  Access Point ARNs. 21 tests.
* `s3-200-error-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-200-error-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-200-error-tests.schema.json>`__:
  For S3 Errors in 200 Responses: Handling of S3 responses that carry an Error
  document in the body of a 2xx reply, and of responses that must not be treated
  that way. 4 tests.
* `s3-express-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-tests.schema.json>`__:
  For S3 Express One Zone: Endpoint routing, checksum defaults, signing,
  presigned URLs, bucket name classification, auth flow selection and session
  credential caching for S3 Express One Zone. 62 tests.
* `s3-us-east-1-regional-endpoint-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-us-east-1-regional-endpoint-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-us-east-1-regional-endpoint-tests.schema.json>`__:
  For S3 us-east-1 Regional Endpoint: Endpoint resolution for us-east-1 under
  the legacy and regional settings, and precedence between the client option,
  environment variable and shared config setting. 13 tests.
