.. _aws-identity-resolvers-s3-access-grants:

==================================
S3 Access Grants Identity Resolver
==================================

`S3 Access Grants`_ lets an administrator grant access to AWS S3 data sets
and prefixes to directory users, groups, and applications. A grant is a
resource-driven permission. A caller does not assume a single role. Instead,
the caller asks AWS S3 Control for temporary credentials that are scoped to
a bucket, a permission level, and an object key prefix, and then uses those
credentials with some S3 data plane operations.

A client supports this through an identity resolver that calls S3 Control, and
an auth scheme resolver that tells the identity resolver which bucket prefix
and permission an operation needs. Both are installed on an S3 client by an
opt-in plugin.

The end-to-end sequence for a caller that signs in through IAM Identity Center
is:

1. The caller obtains IAM Identity Center credentials, for example with a
   command line tool.
2. An STS client configured with those credentials calls ``AssumeRole`` for a
   role that is allowed to call S3 Control.
3. An S3 Control client configured with the role credentials calls
   ``GetDataAccess`` and receives credentials scoped to the grant.
4. An S3 client configured with the grant credentials reads the object.

The client performs steps 2 to 4 for the caller, with additional steps for
caching and cross-region bucket access.

A client MAY implement this feature with the architecture it already has, such
as middleware or request handlers, in place of the plugin, auth scheme
resolver, and identity resolver described below. A client that does so MUST
translate the behavior in this page to its architecture. See
`Clients without plugins`_.

.. _S3 Access Grants: https://aws.amazon.com/s3/features/access-grants/


Plugin
------

S3 Access Grants MUST be supported as a plugin that can be applied to an S3
client. The plugin MUST be opt-in: the feature is active only when the caller
adds the plugin to the client. The plugin MUST be called
``S3AccessGrantsPlugin``, or the equivalent for the language's naming
convention. The plugin MUST do the following.

1. Configure the S3 client's auth scheme resolver to be an instance of
   ``S3AccessGrantsAuthSchemeProvider``. This resolver MUST decorate the auth
   scheme resolver that is configured on the S3 client.
2. Set the S3 client's identity resolver to be an instance of
   ``S3AccessGrantsIdentityProvider``. This resolver MUST decorate the SigV4
   identity resolver that is configured on the S3 client. It MUST be given the
   S3 client's configured credentials, region, FIPS option, and dual-stack
   option, and the plugin's configurable options.

The plugin MUST support these options.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Option
      - Description
    * - Caching
      - Enables or disables caching of the credentials that the identity
        resolver fetches. The default is enabled. Clients MAY support options
        for the expiration and maximum size of cache entries.
    * - Fallback
      - Enables or disables fallback to the S3 client's own credentials when S3
        Access Grants cannot vend credentials. The default is disabled.
    * - Privilege
      - The S3 Control ``Privilege`` value that is sent in ``GetDataAccess``.
        The default is ``Default``, which is the service default. The caller
        can set ``Minimal``.
    * - Cross Region Bucket Access
      - Enables or disables cross-region bucket access for the S3 client. A
        client whose S3 client has no cross-region bucket access option MAY
        ignore this option.


Auth scheme resolver
--------------------

``S3AccessGrantsAuthSchemeProvider`` composes the auth scheme resolver that is
configured on the S3 client. Its job is to find the bucket prefix and the
permission that the current operation needs, and to attach them to each auth
option as identity properties. It MUST do the following.

1. Call the originally configured S3 auth scheme resolver to get the list of
   auth options.
2. If the auth scheme parameters have no ``bucket``, return the resolved auth
   options and stop.
3. If the operation is not in the table of supported operations below, return
   the resolved auth options and stop. If it is, store the permission for the
   operation.
4. If the operation is ``CopyObject``, take the source bucket from
   ``CopySource``, as the first element of the value split on ``/``, and take
   the destination bucket from ``bucket`` in the auth scheme parameters.

   a. If the buckets are the same, use the least common ancestor of the source
      key and the destination key as the key.
   b. If the buckets differ, fail with the error message
      ``Source bucket and destination bucket must be same``.

5. If the operation is ``DeleteObjects``, use the least common ancestor of the
   keys in the ``Delete.Objects`` list as the key.
6. Create the S3 prefix string ``s3://<bucket>/<key>``, where ``<bucket>`` is
   the ``bucket`` auth scheme parameter and ``<key>`` is the first of these that
   applies:

   a. The key from step 4 or 5.
   b. The ``key`` auth scheme parameter, if it is present and not empty.
   c. The ``prefix`` auth scheme parameter, if it is present and not empty.
   d. ``*``.

7. Set two identity properties on every available auth option: ``permission``,
   with the permission from step 3, and ``prefix``, with the string from
   step 6.

Supported operations
~~~~~~~~~~~~~~~~~~~~

The resolver MUST use this mapping from operation to permission.

.. list-table::
    :header-rows: 1
    :widths: 60 40

    * - Operation
      - Permission
    * - ``HeadObject``
      - ``READ``
    * - ``GetObject``
      - ``READ``
    * - ``GetObjectAcl``
      - ``READ``
    * - ``GetObjectAttributes``
      - ``READ``
    * - ``HeadBucket``
      - ``READ``
    * - ``ListMultipartUploads``
      - ``READ``
    * - ``ListObjectsV2``
      - ``READ``
    * - ``ListObjectVersions``
      - ``READ``
    * - ``ListParts``
      - ``READ``
    * - ``PutObject``
      - ``WRITE``
    * - ``PutObjectAcl``
      - ``WRITE``
    * - ``DeleteObject``
      - ``WRITE``
    * - ``DeleteObjects``
      - ``WRITE``
    * - ``AbortMultipartUpload``
      - ``WRITE``
    * - ``CreateMultipartUpload``
      - ``WRITE``
    * - ``UploadPart``
      - ``WRITE``
    * - ``CompleteMultipartUpload``
      - ``WRITE``
    * - ``CopyObject``
      - ``READWRITE``

For example, ``ListMultipartUploads`` on ``bucket`` with no ``prefix`` produces
the identity properties ``permission: READ`` and ``prefix: s3://bucket/*``.
``PutObject`` with ``key`` produces ``permission: WRITE`` and
``prefix: s3://bucket/key``.

Least common ancestor
~~~~~~~~~~~~~~~~~~~~~

The least common ancestor of a set of object keys is the longest string that
begins every key in the set. If the set has no keys, the result is ``/``.

.. list-table::
    :header-rows: 1

    * - Object keys
      - Least common ancestor
    * - ``A/log.txt``, ``B/log.txt``, ``C/log.txt``
      - Empty string
    * - ``A/A/log.txt``, ``A/B/log.txt``, ``A/C/log.txt``
      - ``A/``
    * - ``A/path12/log.txt``, ``A/path34/B/log.txt``, ``A/path56/C/log.txt``
      - ``A/path``


Identity resolver
-----------------

``S3AccessGrantsIdentityProvider`` resolves an AWS identity through an S3
client, an STS client, and an S3 Control client. It MUST wrap the SigV4
identity resolver that is configured on the S3 client.

Its constructor MUST accept:

* The identity resolver that was originally configured on the S3 client.
* The plugin's values for caching, privilege, and fallback.
* The credentials, region, FIPS option, and dual-stack option of the S3
  client.
* S3 and STS clients supplied by the caller.
* S3 Control client options supplied by the caller, which are used to build an
  S3 Control client.

To resolve an identity, the resolver MUST do the following.

1. Resolve an identity with the originally configured identity resolver.
2. Read the identity properties of the request. If they do not contain
   ``permission`` and ``prefix``, return the identity from step 1 and stop.
3. If the client's S3 client supports cross-region bucket access and the option
   is enabled, call S3 ``HeadBucket`` to find the region of the bucket. A
   successful response carries the region in ``BucketRegion``. An error
   response carries it in the ``x-amz-bucket-region`` header. The resolver MUST
   NOT fetch S3 Access Grants credentials for this ``HeadBucket`` call, to
   avoid recursion. It uses the first of these S3 clients that is available:

   a. The S3 client that the caller originally created, if the client's
      architecture allows it.
   b. The S3 client supplied to the constructor.
   c. An S3 client that the resolver creates and memoizes, with the
      credentials, region, FIPS option, and dual-stack option of the original
      S3 client.

   If the S3 client does not support cross-region bucket access, continue with
   the region that is configured on the original S3 client.
4. Create an S3 Control client, and memoize it per region. It uses the
   configured credentials, the S3 Control client options passed to the
   resolver, and the region, FIPS option, and dual-stack option of the original
   S3 client. If cross-region bucket access is supported and enabled, the
   region MUST be the region of the bucket.
5. Find the account ID of the caller.

   a. If the identity from step 1 has a non-empty account ID, use it.
   b. Otherwise, call STS ``GetCallerIdentity`` and use the account ID in the
      response. The resolver uses the STS client supplied to the constructor,
      or an STS client that it creates and memoizes with the configured
      credentials, region, FIPS option, and dual-stack option of the original
      S3 client. If cross-region bucket access is supported and enabled, the
      region MUST be the region of the bucket.

6. Call S3 Control ``GetAccessGrantsInstanceForPrefix`` with the account ID
   from step 5 and the S3 prefix. Parse ``AccessGrantsInstanceArn`` from the
   response with an ARN parser. Its account ID is the account ID of the bucket
   owner.
7. Call S3 Control ``GetDataAccess`` with the bucket owner's account ID from
   step 6, the S3 prefix as the target, the permission, and the configured
   privilege, if any. If the response has status code 200, return a new AWS
   identity built from the ``Credentials`` structure in the response and stop.
8. If the response is an error with status code 403, access is denied.

   a. If fallback is enabled, return the S3 client's originally configured
      credentials. The client SHOULD log or warn that the fallback occurred.
   b. If fallback is not enabled, raise the service error.

The same sequence in outline:

.. code-block:: text

    Cross-region access enabled:
        S3.HeadBucket                        -> bucket region
    otherwise:
        use the S3 client's region

    Identity has no account ID:
        STS.GetCallerIdentity                -> caller account ID
    otherwise:
        use the identity's account ID

    S3Control.GetAccessGrantsInstanceForPrefix -> bucket owner account ID
    S3Control.GetDataAccess                    -> credentials for the grant


S3 Express buckets
~~~~~~~~~~~~~~~~~~

S3 Access Grants does not support S3 Express buckets. If both S3 Express
authentication and S3 Access Grants are enabled and a request targets an S3
Express bucket, the client MUST skip S3 Express authentication and use S3
Access Grants authentication.


Caching
-------

Clients SHOULD cache S3 Access Grants results. Caching is not required for the
feature to work, but it is strongly recommended because it reduces latency and
the number of calls to S3, S3 Control, and STS. A client that does not cache
MUST have a valid technical reason. Caching SHOULD be implemented inside the
identity resolver. Four caches are used.

Bucket region cache
~~~~~~~~~~~~~~~~~~~

The bucket region cache maps a bucket, parsed from the S3 prefix, to a region.
A client whose S3 client does not support cross-region bucket access does not
use this cache.

Before calling ``HeadBucket``, the resolver checks the cache with the bucket
name. On a miss, it calls S3 and stores the resolved region. If the client
already has a bucket region cache for other features, such as redirect
handling, it SHOULD use that cache instead of a new one.

.. list-table::
    :header-rows: 1

    * - S3 client region
      - Bucket
      - Result
      - Resolved region
    * - ``us-west-2``
      - ``bucket1``
      - Miss. ``HeadBucket`` returns an error with ``us-east-1``.
      - ``us-east-1``
    * - ``us-west-2``
      - ``bucket2``
      - Miss. ``HeadBucket`` succeeds with ``us-west-2``.
      - ``us-west-2``
    * - ``us-west-2``
      - ``bucket1``
      - Hit
      - ``us-east-1``

Regional S3 Control cache
~~~~~~~~~~~~~~~~~~~~~~~~~

The regional S3 Control cache maps a region, from the bucket region cache, to an
S3 Control client for that region. A client whose S3 client does not support
cross-region bucket access does not use this cache.

Before calling S3 Control, the resolver checks the cache with the region. On a
miss, it builds an S3 Control client for the region of the bucket, or stores
the S3 Control client that the caller supplied, and caches it.

Account ID cache
~~~~~~~~~~~~~~~~

The account ID cache maps a bucket, parsed from the S3 prefix, to the account
ID of the bucket owner. Before calling ``GetAccessGrantsInstanceForPrefix``,
the resolver checks the cache with the bucket name. On a miss, it calls S3
Control and stores the resolved account ID.

Clients MAY support configuration of this cache. A client that does SHOULD
support at least a maximum size, with a default of 1,000, and an expiration,
with a default of 10 minutes.

Access Grants cache
~~~~~~~~~~~~~~~~~~~

The Access Grants cache maps a key to a resolved identity. The key combines the
AWS identity (``AccessKeyId`` and ``SecretAccessKey``), the permission
(``READ``, ``WRITE``, or ``READWRITE``), and the S3 prefix.

Before calling ``GetDataAccess``, the resolver looks up the cache in this
order. The first hit is returned, and later steps are skipped.

1. Look up the S3 prefix from most specific to least specific by folder. Check
   the prefix, then split it on the last ``/`` and check the first part, and
   repeat until the prefix is ``s3:``.
2. If the permission is ``READ`` or ``WRITE`` and step 1 found nothing, repeat
   step 1 with the permission ``READWRITE``.
3. Look up the S3 prefix from most specific to least specific by character.
   Check the prefix with ``*`` appended, then remove the last character of the
   prefix and repeat, until the prefix is ``s3://``.
4. If the permission is ``READ`` or ``WRITE`` and step 3 found nothing, repeat
   step 3 with the permission ``READWRITE``.

If nothing is found, the resolver calls S3 Control ``GetDataAccess``.

* If it returns credentials, the resolver uses the credentials' expiration as
  the time to live of the cache entry. If ``MatchedGrantTarget`` in the
  response ends with ``*``, it caches the identity under the key with the S3
  prefix with the trailing ``/*`` removed. It then returns the identity.
* If it fails with ``AccessDenied``, the resolver does not cache a value and
  raises the error to the caller.

Clients MAY support configuration of this cache. A client that does SHOULD
support at least a maximum size, with a default of 30,000.

For example, suppose a grant for ``s3://bucket/folder/*`` and that these
requests are made in order.

.. list-table::
    :header-rows: 1

    * - Credentials
      - Permission
      - Prefix
      - Result
    * - ``Creds1``
      - ``READ``
      - ``s3://bucket/folder/subfolder/file``
      - Miss. ``GetDataAccess`` returns ``Identity1``.
    * - ``Creds1``
      - ``READ``
      - ``s3://bucket/folder/file``
      - Hit. ``Identity1``.
    * - ``Creds2``
      - ``READ``
      - ``s3://bucket/folder/file``
      - Miss. ``GetDataAccess`` returns ``Identity2``.
    * - ``Creds1``
      - ``READWRITE``
      - ``s3://bucket/folder/file``
      - Hit. ``Identity1``.
    * - ``Creds1``
      - ``READ``
      - ``s3://bucket/fold``
      - Hit. ``Identity1``.


Clients without plugins
-----------------------

A client without a plugin architecture SHOULD implement this feature through
the extension point that it already exposes, such as middleware, request
handlers, or a client configuration option. If it uses a client configuration
option, it SHOULD follow this approach.

* Add a boolean option named ``AccessGrants``, adjusted to the language's
  naming convention, whose default is ``false``.
* Add an option named ``AccessGrantsCredentialsProvider``, adjusted likewise,
  that fetches and refreshes the credentials and accepts values for fallback,
  caching, and privilege.

A client MUST NOT add shared configuration file settings or environment
variables for this feature. The feature is opt-in by adding a plugin, and a
plugin cannot be added from shared configuration or from the environment.

A client that uses refreshable credentials providers SHOULD NOT cache
credentials in cache entries that expire. It SHOULD cache a credentials
provider that has no expiration and let the provider manage the expiration of
its credentials.

The plugin and its supporting code SHOULD be packaged in a separate library if
artifact size is a concern. Otherwise, they MAY be distributed in the S3
package.

Test cases
----------

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `s3-access-grants-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/s3-access-grants-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/s3-access-grants-tests.schema.json>`__:
  Auth scheme provider output, least common ancestor, identity provider call
  sequence and cache behavior for the S3 Access Grants identity resolver. 20
  tests.
