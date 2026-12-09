.. _aws-identity-resolvers-imds:

=======================================
EC2 Instance Metadata Service Resolvers
=======================================

AWS EC2 exposes a link-local HTTP service on each instance, the Instance
Metadata Service (IMDS). It serves data about the instance, including
temporary credentials for the instance's IAM role. This page specifies a
client for IMDS and an identity resolver that retrieves AWS credentials
through that client. Both use IMDSv2, which fetches a session token with a
``PUT`` request and presents it on every ``GET`` request for metadata.

IMDS has no service model. The metadata client therefore exposes a generic
``get`` operation over a path and does not generate typed operations.


IMDS client
-----------

Client class
~~~~~~~~~~~~

The client class SHOULD be named ``EC2Metadata`` and SHOULD be accessible from
a core package or top-level scope of the client library. This avoids a name
conflict with a generated ``EC2Metadata`` service client, should one exist.


Client configuration
~~~~~~~~~~~~~~~~~~~~

The client MUST support the following options.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Option
      - Description
    * - ``retries``
      - The number of retry attempts for a failed request. The default is 3.
    * - ``endpoint``
      - The endpoint of IMDS. The value MUST be a URI with a valid scheme. If
        it does not have a valid scheme, client creation MUST fail and return
        an error. Clients that already support ``endpoint`` configuration MUST
        NOT change their parsing and validation behavior.
    * - ``port``
      - The port of the endpoint. The default is 80.
    * - ``token_ttl``
      - The time to live of the session token, in seconds. The default is
        21,600 (6 hours), which is the maximum that IMDS allows.

The client SHOULD support the following option.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Option
      - Description
    * - ``endpoint_mode``
      - The address family of the default endpoint. The supported values are
        ``IPv4`` and ``IPv6``. If the value is neither, the client SHOULD fail
        and raise an error. The default is ``IPv4``.

The client SHOULD support the following options. They MAY be named
differently to follow language conventions.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Option
      - Description
    * - ``http_open_timeout``
      - The number of seconds to wait for the connection to open. The default
        is 1 second.
    * - ``http_read_timeout``
      - The number of seconds to wait for one chunk of data to be read. The
        default is 1 second.
    * - ``http_debug_output``
      - An output stream for debugging.
    * - ``backoff``
      - The number of seconds to sleep between retries, or a caller-provided
        backoff function. This overrides the default exponential backoff.

Clients MAY support additional options.


Endpoint resolution
~~~~~~~~~~~~~~~~~~~

The client resolves the endpoint from the first of these sources that is
present.

1. The ``endpoint`` option. The client MUST use an explicitly provided
   endpoint.
2. The ``AWS_EC2_METADATA_SERVICE_ENDPOINT`` environment variable. A client
   MAY read this variable, although this is not recommended. A client that
   reads it MUST connect to the configured endpoint when it is set.
3. The ``ec2_metadata_service_endpoint`` key in the ``~/.aws/config`` profile.
   A client MAY read this key.
4. The default endpoint for the endpoint mode.

If no endpoint is configured, the client resolves the endpoint mode from the
first of these sources that is present, when ``endpoint_mode`` is supported.

1. The ``endpoint_mode`` option.
2. The ``AWS_EC2_METADATA_SERVICE_ENDPOINT_MODE`` environment variable. A
   client MAY read this variable, although this is not recommended.
3. The ``ec2_metadata_service_endpoint_mode`` key in the ``~/.aws/config``
   profile. A client MAY read this key.
4. ``IPv4``.

The default endpoint for each endpoint mode is:

.. list-table::
    :header-rows: 1

    * - Endpoint mode
      - Endpoint
    * - ``IPv4``
      - ``http://169.254.169.254``
    * - ``IPv6``
      - ``http://[fd00:ec2::254]``

If the client does not support ``endpoint_mode``, the default endpoint is
``http://169.254.169.254``. A client that does not read ``~/.aws/config`` skips
the configuration file sources in both lists.

.. list-table::
    :header-rows: 1

    * - Endpoint mode option
      - Endpoint mode variable
      - Endpoint mode in config
      - Resolved endpoint mode
    * - Unspecified
      - Unspecified
      - Unspecified
      - ``IPv4``
    * - ``IPv4``
      - Any
      - Any
      - ``IPv4``
    * - ``IPv6``
      - Any
      - Any
      - ``IPv6``
    * - Unspecified
      - ``IPv6``
      - Any
      - ``IPv6``
    * - Unspecified
      - Unspecified
      - ``IPv6``
      - ``IPv6``

.. list-table::
    :header-rows: 1

    * - Endpoint mode
      - ``AWS_EC2_METADATA_SERVICE_ENDPOINT``
      - ``ec2_metadata_service_endpoint`` in config
      - Resolved endpoint
    * - ``IPv4``
      - Unspecified
      - Unspecified
      - ``http://169.254.169.254``
    * - ``IPv6``
      - Unspecified
      - Unspecified
      - ``http://[fd00:ec2::254]``
    * - Any
      - ``http://169.254.169.200``
      - Any
      - ``http://169.254.169.200``
    * - Any
      - Unspecified
      - ``http://[fd00:ec2::200]``
      - ``http://[fd00:ec2::200]``


Endpoint errors
^^^^^^^^^^^^^^^

A configured endpoint can be unreachable or can fail to serve instance
metadata. The client MUST report both cases to the caller as errors.

An endpoint that is not a valid URI, or that cannot be connected to, surfaces
as a connection failure. The client MUST report that the configured endpoint
is invalid, based on the connection error.

If the client connects but the endpoint does not serve IMDS, the response has
an unexpected status code. The client MUST treat any response with a non-200
status code as an error. The error SHOULD include the response status code,
the meaning of the status code, and the full endpoint with the request path and
query, so that the caller can tell this failure apart from others.


Client interface
~~~~~~~~~~~~~~~~

The client class MUST implement a method named ``get``. The method MUST take a
string ``path`` as input and MUST return the response body as a string.

Clients SHOULD NOT implement convenience methods for specific metadata, such as
``get_region`` or ``get_instance_id``. The set of metadata paths changes with
IMDS, and a generic method supports new paths without a client change.

Clients MAY implement methods that simplify response parsing, such as
``get_list`` and ``get_json``, when parsing the response is difficult in the
client's language. Such clients MUST document on ``get`` when it is appropriate
to use these methods.

.. code-block:: text

    client = EC2Metadata(token_ttl = 60)

    # A string value
    client.get("/latest/meta-data/placement/region")      # "us-west-2"

    # A JSON document, parsed by the caller
    client.get("/latest/dynamic/instance-identity/document")

    # A directory listing, whose entries are separated by line feeds (ASCII 10)
    client.get("/latest/meta-data")                       # "ami-id\nami-launch-index\n..."


Fetching tokens
~~~~~~~~~~~~~~~

Before a request for metadata, ``get`` MUST fetch a session token if the client
has no token or if its token has expired. The client MUST make a ``PUT``
request to the ``/latest/api/token`` path of the endpoint with these headers.

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Header
      - Value
    * - ``x-aws-ec2-metadata-token-ttl-seconds``
      - The ``token_ttl`` value, in seconds.
    * - ``User-Agent``
      - The value that the client uses for any other service client.

.. code-block:: http

    PUT /latest/api/token HTTP/1.1
    Host: 169.254.169.254
    x-aws-ec2-metadata-token-ttl-seconds: 21600

A successful response has status code 200. Its body is the token value, and its
``x-aws-ec2-metadata-token-ttl-seconds`` header is the token's time to live in
seconds. The client MUST store both values.

The ``PUT`` request can fail with these status codes. The client MUST NOT retry
a request that fails with either of them.

* ``400``: the request has missing or invalid parameters. A client that follows
  IMDSv2 correctly receives this only if ``token_ttl`` is not an integer
  represented as a string. A client MAY validate ``token_ttl`` as an integer
  and convert it to a string.
* ``403``: IMDS is turned off or is not permitted by policy.

Token fetching SHOULD be thread safe.

A client MAY keep tokens in a private ``Token`` type. Such a type SHOULD take
the token ``value`` and ``ttl`` on initialization and SHOULD record the
creation time. A token is expired when the time elapsed since its creation is
greater than its ``ttl``.


Getting metadata
~~~~~~~~~~~~~~~~

The client MUST make a ``GET`` request to the endpoint with the given ``path``
and these headers.

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Header
      - Value
    * - ``x-aws-ec2-metadata-token``
      - The token value.
    * - ``User-Agent``
      - The value that the client uses for any other service client.

A successful response has status code 200. The client MUST return the response
body from ``get``.

The ``GET`` request can fail with these status codes.

* ``401``: the token has expired. The client MUST retry the request.
* ``404``: IMDS does not support the path. The client MUST NOT retry the
  request.


Retrying
~~~~~~~~

The client MUST retry failed requests with exponential backoff. This includes
failed requests for a session token. A retry MUST repeat the entire ``get``
call, so it MUST fetch a new session token if the current token has expired.

Clients SHOULD NOT implement more advanced retry behavior. The client does not
need it to function.


Containers and the hop limit
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

IMDSv2 is configured with a hop limit of 1 by default, and ``PUT`` requests for
a session token fail from inside a self-managed container. Clients SHOULD
document this case, link to the
`IMDS configuration guide`_, and tell callers that they might need a larger hop
limit. AWS EKS configures instances with a hop limit of 2.

.. _IMDS configuration guide: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html#instance-metadata-transition-to-version-2


Existing clients
~~~~~~~~~~~~~~~~

A client that already has an IMDS client can keep behavior that existing
callers depend on. A requirement in this page that is stated as MUST can be
disregarded if following it would break backward compatibility.


IMDS credentials resolver
-------------------------

The IMDS credentials resolver retrieves the temporary credentials of the
instance's IAM role. It SHOULD use the IMDS client defined on this page rather
than bundle IMDS client behavior into the resolver. The resolver MUST
communicate with IMDS according to the client requirements above. In
particular:

* It MUST follow the same semantics for fetching and caching the session token.
* It MUST NOT fall back to IMDSv1 when it fails to retrieve a token, unless
  the client already supports IMDSv1 fallback and removing it would break
  backward compatibility. If it cannot obtain a token and has no fallback, the
  resolver MUST fail to retrieve credentials.

Caching, refresh, and static stability of the resolved credentials are
specified in :ref:`sigv4-identity-resolvers-refresh` and apply to this
resolver. See :ref:`aws-client-customizations-static-stability` for the static
stability behavior of AWS clients.


Configuration
~~~~~~~~~~~~~

The resolver SHOULD expose one of these, whichever is idiomatic for the client:

* The same options as the IMDS client.
* A way to supply an IMDS client that is already configured.

In either case, the resolver MUST support the ``endpoint`` and
``endpoint_mode`` configuration of the IMDS client.

Disabling IMDS credentials
^^^^^^^^^^^^^^^^^^^^^^^^^^

The resolver MUST support a setting that disables fetching credentials from
IMDS. The setting SHOULD be a boolean where possible. When the value is parsed
from a string, such as from an environment variable, matching MUST be
case-insensitive.

.. list-table::
    :header-rows: 1
    :widths: 40 30 30

    * - Source
      - Key
      - Requirement
    * - Environment variable
      - ``AWS_EC2_METADATA_DISABLED``
      - MUST
    * - Configuration file
      - ``disable_ec2_metadata``
      - MUST

Clients MAY support additional platform-specific sources, such as system
properties or application stores.

When the setting is ``true``, the resolver MUST behave as it does when IMDS is
not available in the local environment. The default is ``false``.


Retrieving credentials
~~~~~~~~~~~~~~~~~~~~~~

The resolver MUST take these steps to resolve credentials.

1. Obtain an IMDSv2 session token.

2. Resolve the profile name.

   a. If the client was supplied a profile name, or the resolver already
      stored one, skip to step 3.
   b. Otherwise, make a ``GET`` request to
      ``/latest/meta-data/iam/security-credentials/`` with the IMDSv2 token
      header. The response body is the profile name.

      .. code-block:: http

          HTTP/1.1 200 OK
          Content-Type: text/plain

          my-profile-name

      The resolver MUST store the profile name for later invocations that
      refresh the credentials.

3. Make a ``GET`` request to
   ``/latest/meta-data/iam/security-credentials/{profileName}``. The request
   MUST include the IMDSv2 token header and the extended credentials header
   described below.

   .. code-block:: http

       GET /latest/meta-data/iam/security-credentials/my-profile-name HTTP/1.1
       Host: 169.254.169.254
       X-aws-ec2-metadata-token: <token>
       X-amzn-extended: 1

   A response from an IMDS that supports the extended header includes the
   account ID.

   .. code-block:: http

       HTTP/1.1 200 OK
       Content-Type: text/plain

       {
         "Code" : "Success",
         "LastUpdated" : "2026-08-19T18:00:00Z",
         "Type" : "AWS-HMAC",
         "AccessKeyId" : "ASIAIOSFODNN7EXAMPLE",
         "SecretAccessKey" : "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
         "Token" : "AQoEXAMPLEH4aoAH0gNCAPyJxz4BlCFFxWNE1OPTgk5TthT+FvwqnKw...(truncated)",
         "Expiration" : "2026-08-19T19:00:00Z",
         "AccountId" : "123456789012"
       }

   A response from an IMDS that does not support it omits ``AccountId``.

   .. code-block:: http

       HTTP/1.1 200 OK
       Content-Type: text/plain

       {
         "Code" : "Success",
         "LastUpdated" : "2026-08-19T18:00:00Z",
         "Type" : "AWS-HMAC",
         "AccessKeyId" : "ASIAIOSFODNN7EXAMPLE",
         "SecretAccessKey" : "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
         "Token" : "AQoEXAMPLEH4aoAH0gNCAPyJxz4BlCFFxWNE1OPTgk5TthT+FvwqnKw...(truncated)",
         "Expiration" : "2026-08-19T19:00:00Z"
       }

4. Parse ``AccessKeyId``, ``SecretAccessKey``, ``Token``, ``Expiration``, and
   ``AccountId`` into credentials and return them.

   a. ``AccessKeyId`` and ``SecretAccessKey`` MUST be present. The resolver
      MUST fail if either is absent.
   b. ``Token`` and ``Expiration`` are optional. The resolver MUST handle their
      absence.
   c. ``AccountId`` is optional. If present, the resolver MUST attach it to the
      resolved credentials. If absent, the resolver MUST still return the
      credentials, with no account ID.
   d. Parsing MUST NOT fail when well-formed JSON contains unexpected fields.
      The resolver MUST ignore fields that this page does not define.

The resolver MUST be thread safe, in the manner that is idiomatic to the
client.


Extended credentials header
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The ``X-amzn-extended: 1`` header asks IMDS for a credentials response that
includes the ``AccountId`` field.

* The resolver MUST send this header on the credentials ``GET`` request in
  step 3.
* The header name MUST be ``X-amzn-extended`` and the value MUST be ``1``.
  HTTP header names are case-insensitive, but the resolver SHOULD use this
  exact casing.
* The resolver MUST NOT send the header on ``PUT /latest/api/token``, on
  ``GET /latest/meta-data/iam/security-credentials/``, or on any other IMDS
  path.
* If IMDS does not recognize the header, as on older instances, mocks, and
  proxies, it returns the standard response without ``AccountId``. This is not
  an error.
* There is no setting that disables the header. The resolver always sends it.


Account ID
^^^^^^^^^^

When the response contains ``AccountId``, the resolver MUST attach it to the
resolved identity in the same way as other credentials resolvers that supply an
account ID, such as the profile, process, and environment variable resolvers.
The account ID MUST be available to endpoint resolution through the same
mechanism that those resolvers use for account-based endpoints.


Business metrics
~~~~~~~~~~~~~~~~

When the resolver returns credentials, the client MUST record the IMDS
credentials feature in its business metrics. See
:ref:`aws-client-customizations-user-agent`.

Test cases
----------

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `imds-endpoint-environment-variable-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/imds-endpoint-environment-variable-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/imds-endpoint-environment-variable-tests.schema.json>`__:
  IMDS endpoint override cases for AWS_EC2_METADATA_SERVICE_ENDPOINT: configured
  endpoint, default endpoint, unreachable endpoint, and an endpoint that does
  not serve IMDS. 4 tests.
* `imds-client-endpoint-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/imds-client-endpoint-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/imds-client-endpoint-tests.schema.json>`__:
  IMDS client endpoint mode and endpoint resolution cases across client options,
  environment variables, and the config file. 11 tests.
* `imds-v22-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/imds-v22-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/imds-v22-tests.schema.json>`__:
  IMDS credentials provider cases for the v2.2 behavior. 3 tests.
