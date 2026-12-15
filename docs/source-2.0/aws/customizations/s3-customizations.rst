========================
Amazon S3 Customizations
========================

S3 Bucket Addressing
====================

Clients for Amazon S3 SHOULD expose multiple levels of configuration for bucket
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

A client for Amazon S3 MUST expose the option to use `virtual hosting`_ for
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

A client for Amazon S3 MUST expose the option to use `dual-stack endpoints`_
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

A client for Amazon S3 MUST expose the option to use S3 `transfer acceleration`_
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

.. region-begin: aws-customizations-s3-customizations-s3-errors-in-http-200-replies

Errors in HTTP 200 responses
============================

Customization ID: ``aws.s3.errorIn200``

AWS SDKs MUST add a customization to their S3 client to handle HTTP OK replies
with an error specified in the XML payload. AWS SDKs MUST NOT perform this check
for any other service. A root XML element named ``Error`` replaces a service
modeled payload XML root element. Without this customization, a client treats an
HTTP 200 response as a successful response, as the ``restXml`` protocol does for
every other service.

S3 Operations to apply the customization
----------------------------------------

This customization MUST be applied to all S3 operations with a structured XML
response. The response MUST NOT have a streaming binary payload or event-stream.
In the modeling language, this means all S3 operations with a response that does
not contain a member with an ``@httpPayload`` of either

- ``@streaming blob``,
- ``@streaming union``,
- ``string``.

These are the operations that match the following selector:

::

   // Operations that do not
   operation :not(:test(
       // have output structures
       -[output]-> structure
       // with @httpPayload members
       > member[trait|httpPayload]
       // that target either
       > :is(
           // streaming shapes (raw object data, event streams, etc.)
           [trait|streaming],
           // plain text unstructured information (bucket policies, etc.)
           string)))

Logic for HTTP 200-with-error response handling
-----------------------------------------------

AWS SDKs that receive an HTTP 200 OK response for S3 MUST check to see if the
response contains a root element named ``Error``. If the root XML element in the
200 response is not named ``Error``, the AWS SDK MUST continue regular AWS SDK
response handling and MUST NOT apply the logic described below.

If the ``Code`` child element of the root ``Error`` XML element is either
``SlowDown`` or ``InternalError``, the AWS SDK MUST deserialize this XML element
to the same object that would be used by the AWS SDK for a generic 5XX error
response. The AWS SDK SHOULD handle any other value in the ``Code`` element as
an unknown error.

After deserializing a 200-with-error response to an error object, the AWS SDK
MUST handle such error in a way how the AWS SDK normally handles errors,
including retrying the request where applicable.

The handling MUST NOT be applied to XML replies where an error is modeled as a
part of the reply structure, such as the ``Error`` elements of a
``DeleteResult`` or the asynchronous errors of an S3 Control
``DescribeMultiRegionAccessPointOperation`` result. In those replies ``Error``
is not the root element.

Forward compatibility with model updates
----------------------------------------

If the AWS SDK attempts to deserialize the error element to a code generated S3
error type from the service model, the AWS SDK SHOULD ensure forward
compatibility with future service model updates.

The AWS SDK MUST NOT hard-code the list of operations where this customization
applies, instead the list of operations MUST be generated using the selector
above.

Response parsing runtime safety
-------------------------------

The AWS SDK MUST NOT fail the request and MUST NOT crash if the attempt to parse
the response fails. Instead, a regular response handling MUST continue.
Different programming techniques are RECOMMENDED to be used to avoid
unintentional failures during the response handling, such as:

- use a regular expression to test if the response represents an XML document;
- or check if bytes at the beginning of the response payload resembles an XML
  document;
- use try/catch blocks.

Response parsing security
-------------------------

If an XML library is used, the AWS SDK owner MUST check if the library has any
known issues, such as reported security issues, and MUST take into a
consideration common XML parsing pitfalls, such as but not limited to:

- Xml External Entity (XXE) Processing;
- Jumbo Payloads;
- Schema Poisoning;
- XML Entity Expansion.

Response parsing performance
----------------------------

AWS SDKs SHOULD NOT parse the response twice to implement this customization.

Test cases: ``internal-error-in-200``, ``slow-down-in-200``,
``modeled-error-element-is-not-an-error``,
``streaming-response-is-not-checked``.

.. region-end: aws-customizations-s3-customizations-s3-errors-in-http-200-replies

.. region-begin: aws-customizations-s3-customizations-s3-express-one-zone

S3 Express One Zone
===================

Customization ID: ``aws.s3.express``

S3 Express buckets are zonal, and their bucket names follow a format that the S3
endpoint rule set uses to route requests to S3 Express. S3 Express operations
are split into Control (CreateBucket, etc...) and Data (Object operations, like
Get/PutObject) planes, with different endpoints. Data plane operations use an S3
Express specific auth scheme, ``sigv4-s3express``, which establishes bucket
level sessions and reuses those session credentials for subsequent calls. Both
planes use CRC32 for S3 Express calls whenever AWS SDKs compute MD5 for S3. The
S3 Control service has no S3 Express specific customizations.

To support S3 Express, an AWS SDK:

1. Integrates with the S3 Express endpoint rules ('Endpoint rule set
   integration' section)
2. Overrides checksum defaults ('Checksum defaults' section)
3. (Data Plane Only) Executes requests against S3 Express endpoints using a
   custom auth flow ('Session auth' and following sections)

Without this customization, a client sends S3 Express requests with the checksum
defaults of S3, and signs them with the configured SigV4 credentials.

Endpoint rule set integration
-----------------------------

S3 Express requires customers to create buckets using a specific naming format.
The AWS SDK routes requests to either regular s3 or to S3 Express based on that
naming, through the S3 endpoint rule set. From the AWS SDK perspective, the rule
set provides the following information:

- endpoint - endpoint to route to, either control or data S3 Express endpoint if
  its S3 Express request or regular s3 endpoint if its not a S3 Express request
- backend (top level field in endpoint properties) - value of S3Express
  indicates that S3 Express customizations should be applied as described in
  following sections. Note: This field is specified for S3 Express and is not
  present for any other type of bucket.
- auth scheme name - sigv4-s3express is used for S3 Express. Note: value can be
  sigv4 for S3 Express in cases where session auth is disabled and should be
  treated as regular SigV4 auth.

The AWS SDK should perform endpoint resolution early enough in the request chain
that request defaults for flexible checksums can be modified, check the above
mentioned properties from endpoint resolution and perform additional steps as
described below if necessary.

Checksum defaults
-----------------

S3 Express does not support all S3 features, for example MD5 checksums and
Object Tagging.

For unsupported features, the service throws an unsupported exception and AWS
SDKs MUST NOT be aware which features S3 Express does or does not support.
However, there are cases where S3 Express changes the default behavior used by
the AWS SDK on purpose, which requires the AWS SDK to use a different default.
Those cases are listed below. To make a determination whether the AWS SDK should
use a different value, the AWS SDK must check the backend field in the resolved
endpoint properties and if it equals to S3Express then the following
customizations apply.

For checksums, there are 2 cases for regular s3 where AWS SDKs automatically
compute MD5 checksum if one is not provided by the user either through
contentMD5 field or through usage of flexible checksums:

- Operations that have httpRequestChecksum required field set to true in the
  model
- AWS SDK specific customizations for operations like PutObject/UploadPart

For S3 Express AWS SDKs MUST automatically compute CRC32 for any operation where
AWS SDKs compute MD5 for regular S3 (i.e. cases noted above), with the exception
of UploadPart operation, which should not compute any checksum by default for S3
Express. For any AWS SDKs that have customizations that use separate field to
compute checksum for some Operations (ex. computeChecksum field for PutObject),
AWS SDKs must switch to computing CRC32 for S3 Express when that field is set
unless the field name explicitly mentions MD5.

Test cases: the ``s3-express-checksum-defaults`` suite.

Session auth
------------

S3 Express auth is an opt out feature. S3 model defines contextParameter
DisableS3ExpressSessionAuth that controls whether session auth is disabled. The
AWS SDK MUST support the ability for the customer to override
DisableS3ExpressSessionAuth parameter via the
AWS_S3_DISABLE_EXPRESS_SESSION_AUTH environment variable,
s3_disable_express_session_auth shared config file option or through
disableS3ExpressSessionAuth in s3 options on the client. Flag is boolean with
only acceptable values of true and false, with any other value resulting in an
error. Default value is false, and overrides should be considered in the
following order of precedence starting with highest: s3 options, env variable,
shared config variable. The AWS SDKs MUST pass this parameter to Endpoint
Resolver and let resolver figure out which auth scheme should be used.

To support S3 Express auth AWS SDKs MUST support the following changes to the
client. S3 Express auth departs from the typical AWS SDK auth flow of signing
the request using a configured credential provider. Instead, it requires AWS
SDKs to use configured credentials to perform an additional operation to obtain
a bucket-specific, but cacheable, set of credentials, called an
S3ExpressIdentity. Note: that for AWS SDKs that support request level credential
override, request level credentials MUST be used to derive S3 Express Session
credentials in the same way as client level credentials.

S3ExpressIdentity can be defined as follows

::

   interface S3ExpressIdentity {
       String accessKeyId();
       String secretAccessKey();
       String sessionToken();
       Date expiration();
   }

An S3ExpressIdentityProvider interface retrieves an S3ExpressIdentity by using
the configured credentials, similar to the following Java example.

::

   interface S3ExpressIdentityProvider {
       CompletableFuture<S3ExpressIdentity> getS3ExpressIdentity(
                                               AwsCredentials awsIdentity,
                                               PropertyBag identityProperties);
   }

AWS SDKs can implement either the interfaces described above or the identity
interfaces of the `identity and auth client
guidance <https://smithy.io/2.0/guides/client-guidance/identity-auth.html>`__.

AWS SDKs that already provide a way to override credential providers MUST
support user overriding the default implementation of S3ExpressIdentityProvider.
Since S3ExpressIdentityProvider is its own entity, override for it MUST be a
separate configuration option, but AWS SDKs are free to choose preferred way to
implement it that align with existing overrides. AWS SDKs that do not support
credential provider override, MAY support override for
S3ExpressIdentityProvider. Override behavior should be similar to how AWS SDKs
override credential providers at the client construction.

If the feature is enabled and the user didn’t override the provider
implementation, the client must construct a default implementation (described in
“Default S3 Express Identity Provider” section below) at init time. Clients MUST
also implement S3 Express signing flow as specified in following sections, but
its up to AWS SDKs whether to introduce separate signer type or to use existing
signers.

At high level, S3 Express auth flow is as follows:

- Endpoint rules can be used determine whether auth type is S3 Express or
  another type.
- If auth type is S3 Express, then the AWS SDK MUST call S3 Express Identity
  Provider to obtain S3 Express identity for this request.
- S3 Express Identity must be passed to S3 Express signer.

Note: the S3 Express identity provider is specific to s3 only and should not be
used for any other services.

Test cases: the ``s3-express-signing`` suite.

CreateSession API
-----------------

S3 Express Data Plane provides a CreateSession API. This is a public API and
uses SigV4 auth. Primary usecase is for AWS SDKs to call it internally, but
customers can also call it themselves and implement their own credentials
caching.

The API returns the following fields

- AccessKeyId/SecretAccessKey - SigV4 credentials.
- SessionToken - S3 Express session token. Value is opaque to clients and client
  must not try to interpret it in any way.
- Expiration - when will the credentials expire.

Even through CreateSession is a Data plane API, it does not require any special
handling from AWS SDKs other than generating a S3 Express-specific endpoint
based on the bucket name.

Default S3 Express Identity Provider
------------------------------------

Prior to making the request, the client must call CreateSession API on S3
Express data plane, which returns credentials that can be used for all other S3
Express data plane calls. The default S3 Express Identity provider must
implement a caching mechanism for S3 Express identities as specified in “S3
Express identity caching and refreshing“ section below for Identities retrieved
from CreateSession.

S3 Express Signer
-----------------

S3 Express Signer is basically an S3 SigV4 signer (Note: S3 Express inherited
all existing S3 modifications to regular SigV4 signer) with a twist that an
additional header MUST be added to the request prior to signing it with SigV4
credentials in the S3ExpressIdentity. The signer must first add sessionToken as
``x-amz-s3session-token`` header to the request. Then the Request must be signed
with SigV4 using access key and secret key from S3 Express Identity. Note: S3
Express SessionToken is different from STS SessionToken and
``X-Amz-Security-Token`` MUST NOT be set for S3 Express requests when S3 Express
Session Credentials are used.

Note: while S3 Express is a zonal service, signing MUST rely on the region
specified during construction of the client. S3 Express does not support any
redirect features of regular S3, and the AWS SDK SHOULD NOT support S3 Express
sending redirect.

S3 Express identity caching and refreshing
------------------------------------------

The default S3 Express Identity Provider implementation MUST cache the S3
Express identity. AWS SDKs should also provide ability to refresh those
identities asynchronously, unless there are technical limitations in doing that,
in which case the AWS SDK can fallback to a sync refresh. Approach is similar to
STS credential refresh in the background but is complicated by credentials being
bucket or access point specific.

Exact details on how to structure cache is left up to each AWS SDK to decide.
However, AWS SDKs MUST include the following info in the cache key in some way -
bucket name, access key id and secret key of the credentials used to obtain S3
Express identity. Bucket name must be included since S3 Express identity is tied
to each bucket. And access key id and secret key from credentials used to obtain
S3 Express session must be included to prevent possibility of confused deputy
attack vector on the cache. Note: confused deputy attack vector is only possible
for AWS SDKs that support request level credential override and AWS SDKs that do
not support that may skip including credential info as part of the key.
Recommended format for the cache key is
``sha256hmac(random_key, access_key_id + secret_key) + bucket_name``, where
random_key is random 64 bytes generated during cache construction.

AWS SDKs cache MUST provide a way to refresh identity, either async (preferred)
or sync. Expiration for identity is specified in output of the create session
call. Default cache implementations MUST provide an automated way to remove
expired credentials from cache - for AWS SDKs that support background refresh
this can be achieved by removing credentials from cache if it has not been used
since last refresh and for AWS SDKs that do not support that alternative is to
prune the cache at predetermined intervals (ex. when another credential is
pulled from cache). Outside of those requirements, AWS SDKs are free to reuse
existing cache implementations.

Recommended cache approach is to use an LRU cache with max size and with
eviction policy for identities that have not been used since the last refresh.
First use of a bucket or an access point adds the identity to the cache.
Identities can be evicted when max size is reached and another access point is
used, or, when a particular Identity was not used since last refresh. Max size
of a cache SHOULD be a fairly high number - 100 max size covers the majority of
S3 Express use cases.

For cases where customer is actively switching between regular and S3 Express
buckets, AWS SDKs must continue to refresh credentials in the background (if
supported), and the only way for credentials to leave the cache is through time
based eviction. Recommended approach for time based eviction is to evict expired
credential if it has not been accessed, since last refresh. To keep track of
credential access AWS SDKs may use a per credential flag that gets set when
credential is refreshed and unset when it is accessed (eviction process can then
remove any expired credentials with the flag set instead of refreshing them).

AWS SDKs should not expose any options to control cache behavior. Customers are
able to modify default caching mechanism either by disabling S3 Express flow
altogether or by providing custom S3 Express Identity Provider implementation.

Presigned URLs
--------------

Presigned URLs follow existing presigned URL rules.

AWS SDKs MUST evaluate endpoint rules and use resolved endpoint and auth scheme.
If resolved auth scheme is S3 Express then S3 Express Identity Credentials MUST
be used and otherwise normal presigned URL generation flow is used. AccessKey
and SecretKey from S3 Express Identity are used for signing and SessionToken is
passed as a separate header (serialized to a query param as
X-Amz-S3session-Token) as specified in Signing section. AWS SDKs MUST support S3
Express for all presigned url APIs in each AWS SDK, and S3 Express fails service
side if particular API is not supported.

Note: Similar to other ephemeral credentials, presigned url expiry is min of
user provided expiry value and credential expiry. AWS SDKs should follow same
policy when retrieving S3 Express session credentials for generating presigned
urls as for when generating normal requests. In practice that means that
presigned URLs generated using S3 Express session credentials have expiry
between lower value at which credentials should be refreshed and max credentials
lifetime (likely range of around 1 to 5 min).

Test cases: the ``s3-express-presigned-urls`` suite.

.. region-end: aws-customizations-s3-customizations-s3-express-one-zone

Test cases
==========

The behavior on this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `s3-error-in-200-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-error-in-200-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-error-in-200-tests.schema.json>`__:
  Which S3 responses whose body contains an Error element are errors. 4 tests.
* `s3-express-checksum-defaults-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-checksum-defaults-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-checksum-defaults-tests.schema.json>`__:
  The default checksum of a request to an S3 Express bucket, compared with a request to a regular S3 bucket, when the user does not specify a checksum through the Content-MD5 header or flexible checksums. 12 tests.
* `s3-express-presigned-urls-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-presigned-urls-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-presigned-urls-tests.schema.json>`__:
  The endpoint and the query parameters of presigned URLs for S3 Express buckets. 2 tests.
* `s3-express-signing-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-signing-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/customizations/tests/s3-express-signing-tests.schema.json>`__:
  The endpoint and the session header of signed S3 data plane requests. 4 tests.
