.. _aws-client-customizations-user-agent:

==========
User agent
==========

AWS clients identify themselves to services in the ``User-Agent`` HTTP header.
The header is a list of metadata sections separated by whitespace. Each section
has a fixed prefix and syntax, and the last section lists the business metrics
the client recorded for the request. This page defines the header syntax, the
content of each section, how business metrics are identified and encoded, and
when the header is written.


Header syntax
=============

Clients MUST use the following syntax for the ``User-Agent`` header value. The
syntax follows `RFC 9110 section 10.1.5`_ and uses the ABNF notation of
`RFC 5234`_. The string is case insensitive.

.. code-block:: text

    sdk-ua-header        = "user-agent:" OWS ua-string OWS
    ua-pair              = ua-name ["#" ua-value]
    ua-name              = token_no_hash
    ua-value             = token
    version              = token
    name                 = token
    language             = token
    sdk-name             = token
    service-id           = token
    os-family            = "windows" / "linux" / "macos" / "android" / "ios" /
                           "watchos" / "tvos" / "visionos" / "other"
    additional-metadata  = "md/" ua-pair
    sdk-metadata         = ("aws-sdk-" sdk-name "/" version)
                           *(RWS additional-metadata)
    ua-metadata          = "ua/2.1"
    api-metadata         = "api/" service-id "#" version
    os-metadata          = "os/" os-family ["#" version]
                           *(RWS additional-metadata)
    language-metadata    = "lang/" language "#" version
                           *(RWS additional-metadata)
    env-metadata         = "exec-env/" name
    business-metrics     = "m/" metric-id *("," metric-id)
    metric-id            = 1*m-char
    m-char               = DIGIT / ALPHA / "+" / "-"
    framework-metadata   = "lib/" name ["#" version]
                           *(RWS additional-metadata)
    appId                = "app/" name

    ua-string            = sdk-metadata RWS
                           ua-metadata RWS
                           [api-metadata RWS]
                           os-metadata RWS
                           language-metadata RWS
                           [env-metadata]
                           ; the remaining sections can appear in any order
                           *(RWS (business-metrics / appId / framework-metadata))

    ; New metadata sections MUST follow this format:
    prefix               = token
    metadata             = prefix "/" ua-pair

    ; token, RWS and OWS are defined in RFC 9110
    OWS                  = *( SP / HTAB )
    RWS                  = 1*( SP / HTAB )
    token                = 1*tchar
    tchar                = "!" / "#" / "$" / "%" / "&" / "'" / "*" / "+" / "-" /
                           "." / "^" / "_" / "`" / "|" / "~" / DIGIT / ALPHA
    token_no_hash        = 1*tchar_no_hash
    tchar_no_hash        = "!" / "$" / "%" / "&" / "'" / "*" / "+" / "-" /
                           "." / "^" / "_" / "`" / "|" / "~" / DIGIT / ALPHA

The following header value is an example. Line breaks are added for display.

.. code-block:: text

    aws-sdk-java/2.15.2 ua/2.1 os/macos#10.13.6 lang/java#1.8.0_265
    md/OpenJDK_64-Bit_Server_VM_25.265-b01 md/vendor#Amazon.com_Inc.
    md/http#crt md/io#async exec-env/lambda m/C,E

The ``ua/2.1`` section carries the version of this syntax. The grammar has no
feature (``ft/``) or configuration (``cfg/``) sections. Clients report features
and configuration values as business metrics instead.


Metadata sections
=================

SDK metadata
------------

Clients MUST begin the header with the client name and version, following the
``sdk-metadata`` syntax. Additional metadata about the client MAY follow the
version.

.. code-block:: text

    aws-sdk-java/2.15.2

UA version
----------

Clients MUST add the ``ua-metadata`` section ``ua/2.1`` immediately after the
SDK metadata.

API metadata
------------

Clients that version service clients independently of the core client library
MUST add ``api-metadata`` in the form ``api/`` *service-id* ``#`` *version*. The
*version* is an opaque version number of the service client. Clients that do
not version service clients independently MAY omit the section.

The *service-id* is the value of the ``sdkId`` property of the service
(see :ref:`service-sdk-id`) with each space replaced by an underscore. The
value is case sensitive.

.. code-block:: text

    api/api_gateway#1.2.3

OS metadata
-----------

Clients MUST add OS metadata. A client SHOULD read the OS name from the
environment and map it to one of the ``os-family`` values. The client MUST use
``os/other`` in these cases:

* The client cannot introspect the host OS. The section is ``os/other``.
* The client cannot map the host OS to an ``os-family`` value, or the OS is a
  simulator. The section is ``os/other`` and the original name is added as
  additional metadata.

Only the OS name and version belong in the ``os`` section. Clients SHOULD
report the CPU architecture as additional metadata. Clients MUST NOT add
sensitive information such as the host IP address.

.. code-block:: text

    os/macos#10.13.6
    os/linux
    os/other
    os/other md/foobar#1.2.3
    os/linux md/arch#x86_64

Language metadata
-----------------

Clients MUST add the language name and version in the form
``lang/`` *language* ``#`` *version*. Clients SHOULD add additional metadata
that helps identify the scope of a problem, for example the name and vendor of
the language runtime.

.. code-block:: text

    lang/java#1.8.0_265 md/OpenJDK_64-Bit_Server_VM_25.265-b01 md/vendor#Amazon.com_Inc.

Execution environment metadata
------------------------------

If the ``AWS_EXECUTION_ENV`` environment variable is set, clients MUST add its
value in an ``exec-env`` section.

.. code-block:: text

    exec-env/lambda

Framework metadata
------------------

A client that is loaded and used by a framework that the client's maintainers
own MUST add a ``lib`` section for that framework. Additional metadata MAY
follow. A framework is not a feature of the client.

.. code-block:: text

    lib/chalice#1.2.3

Application ID
--------------

Customers can set an application ID that identifies their application. The
value defaults to unset. When a value is set, clients MUST add it in an
``app`` section.

Clients resolve the value from the following sources, in order of precedence:

1. Client configuration
2. The ``AWS_SDK_UA_APP_ID`` environment variable
3. The ``sdk_ua_app_id`` key in the shared config file (``~/.aws/config``)

Clients MAY support additional language specific sources.

The value SHOULD be at most 50 characters. If the value is longer, the client
MUST log a warning once, when it resolves the configuration.

.. code-block:: text

    app/123456


Validation
==========

Header values can contain only these characters:

.. code-block:: text

    "!" / "#" / "$" / "%" / "&" / "'" / "*" / "+" / "-" / "." /
    "^" / "_" / "`" / "|" / "~" / DIGIT / ALPHA / "/"

Clients MUST validate the header value and replace each illegal character with
a hyphen. For example, ``Java_HotSpot_(TM)_64-Bit_Server_VM`` contains ``(`` and
``)``, so a client sends ``Java_HotSpot_-TM-_64-Bit_Server_VM``. An application
ID of ``1234(`` is sent as ``app/1234-``.


Header size
===========

The syntax does not define a maximum length for the header. A long header can
hurt the latency of latency-sensitive applications. Clients SHOULD keep the
header short. Product names in additional metadata SHOULD be brief, and clients
SHOULD generate only the metadata needed to identify the product. The business
metrics list has its own size limit.


Client configuration
====================

Clients SHOULD expose a configuration setting that lets customers and
third-party libraries add a suffix to the header. Clients MUST NOT expose a
setting that lets customers override the entire header value.


Business metrics
================

A business metric is a boolean observation about a request that describes how
customers use the client, such as whether the request used a paginator or an
S3 Express bucket. Services and client maintainers analyze business metrics in
aggregate across customers. Operational data such as the number of retries or
the latency of a request stage is not a business metric.

A client can record only what happens before it sends the request, so
business metrics never describe response handling.

Metric identifiers
------------------

Each business metric has a human-readable feature ID and an identifier
(the *metric value*). The registry in :ref:`aws-client-customizations-user-agent-registry`
lists them.

Metric values are numbered in a base 64 system with the digits
``A-Z``, ``a-z``, ``0-9``, ``+``, ``-``, in that order, where ``A`` is the
smallest digit and ``-`` the largest. The first metric has the value ``A`` and
the 64th has the value ``-``. The 65th has the value ``AA`` and the 66th has the
value ``AB``. The largest assigned value is ``Ed`` (the 350th metric), which
keeps the encoded list under the size limit below even when a request records
every metric.

Clients SHOULD copy only the identifiers they record into their own source, to
keep the client small. Clients SHOULD define string constants named after the
feature ID.

Capturing metrics
-----------------

Clients MUST record a metric by its identifier at the point where the client
detects the event. A client MUST NOT contain the complete list of metric
identifiers. A client SHOULD contain only the identifiers that its own modules
record. A client MAY hard-code an identifier at the point of detection.

Clients SHOULD keep recorded metrics in a per-request context object. If a
client has no context object available at the point of detection, it MAY use a
thread-local variable, or it MAY pass the information to a location that has
the context object through a response field or an error and record the metric
there.

A client MUST record only boolean metrics. When the event for a metric
occurs, the client MUST add the metric value to the request's list of metrics.
A metric value that is absent from the list means either that the event did not
occur or that the client does not record that metric.

For example, a request that uses an S3 Express bucket (``J``) and is a retry
under the adaptive retry mode (``F``) records the list ``J``, ``F``. The order
of values in the list is not significant.

Encoding the list
-----------------

Clients MUST encode the list as the metric values separated by commas, with no
spaces and no quotes. The list from the previous example encodes as ``J,F``.

The encoded list MUST NOT exceed 1 KiB (1024 bytes). Clients SHOULD check the
length. If the list is longer, the client MUST truncate it back to the last
comma that keeps the result within the limit and drop everything after that
comma, including any partial metric value. For example, truncating
``A,10BC,E`` to at most 5 bytes yields ``A``, not ``A,10B``.

Sending the list
----------------

Clients MUST send the encoded list in the ``m/`` section of the ``User-Agent``
header.

.. code-block:: text

    aws-sdk-php/3.218.1 ua/2.1 os/linux#4.14.294-220.533.AMZN2.X86_64 lang/php#8.0.13 exec-env/aws_ecs_fargate m/J,F

Clients MUST write the ``User-Agent`` header immediately before sending the
request, so that metrics recorded anywhere in the request pipeline are
included. The header is not one of the signed headers, so a client can set it
after it signs the request.


.. _aws-client-customizations-user-agent-registry:

Feature ID registry
-------------------

The following table lists the feature IDs and their metric values. A feature
can apply to only some clients. A client records only the metrics for the
features it implements.

Boolean and enumerated data SHOULD be reported as a feature ID. Additional
metadata (``md/``) SHOULD be reserved for data with high cardinality.

.. list-table::
    :header-rows: 1
    :widths: 35 10 55

    * - Feature ID
      - Metric value
      - Description
    * - ``RESOURCE_MODEL``
      - ``A``
      - An operation called using a Smithy resource shape.
    * - ``WAITER``
      - ``B``
      - An operation called using a waiter.
    * - ``PAGINATOR``
      - ``C``
      - An operation called using a paginator.
    * - ``RETRY_MODE_LEGACY``
      - ``D``
      - An operation called using the legacy retry mode.
    * - ``RETRY_MODE_STANDARD``
      - ``E``
      - An operation called using the standard retry mode.
    * - ``RETRY_MODE_ADAPTIVE``
      - ``F``
      - An operation called using the adaptive retry mode.
    * - ``S3_TRANSFER``
      - ``G``
      - An operation called using the S3 Transfer Manager.
    * - ``S3_CRYPTO_V1N``
      - ``H``
      - An operation called using the S3 Encryption Client V1.
    * - ``S3_CRYPTO_V2``
      - ``I``
      - An operation called using the S3 Encryption Client V2.
    * - ``S3_EXPRESS_BUCKET``
      - ``J``
      - An operation called using the S3 Express feature.
    * - ``S3_ACCESS_GRANTS``
      - ``K``
      - An operation called using the S3 Access Grants feature.
    * - ``GZIP_REQUEST_COMPRESSION``
      - ``L``
      - An operation called using GZIP request compression.
    * - ``PROTOCOL_RPC_V2_CBOR``
      - ``M``
      - An operation called using the Smithy RPC v2 CBOR protocol.
    * - ``ENDPOINT_OVERRIDE``
      - ``N``
      - An operation called using a user provided endpoint URL.
    * - ``ACCOUNT_ID_ENDPOINT``
      - ``O``
      - An operation called using an account ID based endpoint that was resolved by endpoint rules.
    * - ``ACCOUNT_ID_MODE_PREFERRED``
      - ``P``
      - An operation called with account ID mode set to preferred.
    * - ``ACCOUNT_ID_MODE_DISABLED``
      - ``Q``
      - An operation called with account ID mode set to disabled.
    * - ``ACCOUNT_ID_MODE_REQUIRED``
      - ``R``
      - An operation called with account ID mode set to required.
    * - ``SIGV4A_SIGNING``
      - ``S``
      - An operation called using sigv4a signing.
    * - ``RESOLVED_ACCOUNT_ID``
      - ``T``
      - An operation where credential resolution resolved an account ID.
    * - ``FLEXIBLE_CHECKSUMS_REQ_CRC32``
      - ``U``
      - Operation included a CRC-32 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_CRC32C``
      - ``V``
      - Operation included a CRC-32C checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_CRC64``
      - ``W``
      - Operation included a CRC-64 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_SHA1``
      - ``X``
      - Operation included a SHA-1 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_SHA256``
      - ``Y``
      - Operation included a SHA-256 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_WHEN_SUPPORTED``
      - ``Z``
      - The client resolved the configuration ``RequestChecksumCalculation`` to ``WHEN_SUPPORTED``.
    * - ``FLEXIBLE_CHECKSUMS_REQ_WHEN_REQUIRED``
      - ``a``
      - The client resolved the configuration ``RequestChecksumCalculation`` to ``WHEN_REQUIRED``.
    * - ``FLEXIBLE_CHECKSUMS_RES_WHEN_SUPPORTED``
      - ``b``
      - The client resolved the configuration ``ResponseChecksumValidation`` to ``WHEN_SUPPORTED``.
    * - ``FLEXIBLE_CHECKSUMS_RES_WHEN_REQUIRED``
      - ``c``
      - The client resolved the configuration ``ResponseChecksumValidation`` to ``WHEN_REQUIRED``.
    * - ``DDB_MAPPER``
      - ``d``
      - An operation called using a DynamoDB Mapper high level library.
    * - ``CREDENTIALS_CODE``
      - ``e``
      - An operation called using credentials resolved from code, cli parameters, session object, or client instance.
    * - ``CREDENTIALS_JVM_SYSTEM_PROPERTIES``
      - ``f``
      - An operation called using credentials resolved from JVM system properties.
    * - ``CREDENTIALS_ENV_VARS``
      - ``g``
      - An operation called using credentials resolved from environment variables.
    * - ``CREDENTIALS_ENV_VARS_STS_WEB_ID_TOKEN``
      - ``h``
      - An operation called using credentials resolved from environment variables for assuming a role with STS using a web identity token.
    * - ``CREDENTIALS_STS_ASSUME_ROLE``
      - ``i``
      - An operation called using credentials resolved from STS using assume role.
    * - ``CREDENTIALS_STS_ASSUME_ROLE_SAML``
      - ``j``
      - An operation called using credentials resolved from STS using assume role with SAML.
    * - ``CREDENTIALS_STS_ASSUME_ROLE_WEB_ID``
      - ``k``
      - An operation called using credentials resolved from STS using assume role with web identity.
    * - ``CREDENTIALS_STS_FEDERATION_TOKEN``
      - ``l``
      - An operation called using credentials resolved from STS using a federation token.
    * - ``CREDENTIALS_STS_SESSION_TOKEN``
      - ``m``
      - An operation called using credentials resolved from STS using a session token.
    * - ``CREDENTIALS_PROFILE``
      - ``n``
      - An operation called using credentials resolved from a config file(s) profile with static credentials.
    * - ``CREDENTIALS_PROFILE_SOURCE_PROFILE``
      - ``o``
      - An operation called using credentials resolved from a source profile in a config file(s) profile.
    * - ``CREDENTIALS_PROFILE_NAMED_PROVIDER``
      - ``p``
      - An operation called using credentials resolved from a named provider in a config file(s) profile.
    * - ``CREDENTIALS_PROFILE_STS_WEB_ID_TOKEN``
      - ``q``
      - An operation called using credentials resolved from configuration for assuming a role with STS using web identity token in a config file(s) profile.
    * - ``CREDENTIALS_PROFILE_SSO``
      - ``r``
      - An operation called using credentials resolved from an SSO session in a config file(s) profile.
    * - ``CREDENTIALS_SSO``
      - ``s``
      - An operation called using credentials resolved from an SSO session.
    * - ``CREDENTIALS_PROFILE_SSO_LEGACY``
      - ``t``
      - An operation called using credentials resolved from an SSO session in a config file(s) profile using legacy format.
    * - ``CREDENTIALS_SSO_LEGACY``
      - ``u``
      - An operation called using credentials resolved from an SSO session using legacy format.
    * - ``CREDENTIALS_PROFILE_PROCESS``
      - ``v``
      - An operation called using credentials resolved from a process in a config file(s) profile.
    * - ``CREDENTIALS_PROCESS``
      - ``w``
      - An operation called using credentials resolved from a process.
    * - ``CREDENTIALS_BOTO2_CONFIG_FILE``
      - ``x``
      - An operation called using credentials resolved from the credentials section of a boto2 config file.
    * - ``CREDENTIALS_AWS_SDK_STORE``
      - ``y``
      - An operation called using credentials resolved from a profile in an AWS SDK store.
    * - ``CREDENTIALS_HTTP``
      - ``z``
      - An operation called using credentials resolved from an HTTP endpoint.
    * - ``CREDENTIALS_IMDS``
      - ``0``
      - An operation called using credentials resolved from the instance metadata service (IMDS).
    * - ``SSO_LOGIN_DEVICE``
      - ``1``
      - Calling an SSO-OIDC operation as part of the SSO login flow, when using the OAuth2.0 device code grant.
    * - ``SSO_LOGIN_AUTH``
      - ``2``
      - Calling an SSO-OIDC operation as part of the SSO login flow, when using the OAuth2.0 authorization code grant.
    * - ``BEARER_SERVICE_ENV_VARS``
      - ``3``
      - An operation called using a Bearer token resolved from service-specific environment variables.
    * - ``OBSERVABILITY_TRACING``
      - ``4``
      - The client is configured with a non-null, non-noop tracing provider.
    * - ``OBSERVABILITY_METRICS``
      - ``5``
      - The client is configured with a non-null, non-noop metrics provider.
    * - ``OBSERVABILITY_OTEL_TRACING``
      - ``6``
      - The client is configured with an OpenTelemetry tracing provider.
    * - ``OBSERVABILITY_OTEL_METRICS``
      - ``7``
      - The client is configured with an OpenTelemetry metrics provider.
    * - ``CREDENTIALS_COGNITO``
      - ``8``
      - An operation called using credentials resolved from a Cognito Identity or Identity Pool.
    * - ``S3_TRANSFER_UPLOAD_DIRECTORY``
      - ``9``
      - Upload directory operation called using the S3 Transfer Manager.
    * - ``S3_TRANSFER_DOWNLOAD_DIRECTORY``
      - ``+``
      - Download directory operation called using the S3 Transfer Manager.
    * - ``LOGIN_SAME_DEVICE``
      - ``AA``
      - A call to Sign-In's ``CreateOAuth2Token`` from a tool that implemented the login flow, using the same-device workflow.
    * - ``LOGIN_CROSS_DEVICE``
      - ``AB``
      - A call to Sign-In's ``CreateOAuth2Token`` from a tool that implemented the login flow, using the cross-device workflow.
    * - ``CREDENTIALS_PROFILE_LOGIN``
      - ``AC``
      - An operation called using credentials resolved from a login session in a config file.
    * - ``CREDENTIALS_LOGIN``
      - ``AD``
      - An operation called using credentials resolved from a login session.
    * - ``FLEXIBLE_CHECKSUMS_REQ_MD5``
      - ``AE``
      - Operation included a MD5 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_SHA512``
      - ``AF``
      - Operation included a SHA-512 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_XXHASH3``
      - ``AG``
      - Operation included a XXHASH3 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_XXHASH64``
      - ``AH``
      - Operation included a XXHASH64 checksum for request payload.
    * - ``FLEXIBLE_CHECKSUMS_REQ_XXHASH128``
      - ``AI``
      - Operation included a XXHASH128 checksum for request payload.
    * - ``HTTP_CLIENT_AUTO``
      - ``AJ``
      - An operation called using an HTTP client implementation that was chosen and constructed automatically by the client.
    * - ``HTTP_CLIENT_EXPLICIT_INSTANCE``
      - ``AK``
      - An operation called using an HTTP client instance configured explicitly on the client.
    * - ``HTTP_CLIENT_EXPLICIT_FACTORY``
      - ``AL``
      - An operation called using an HTTP client factory configured explicitly on the client.
    * - ``SSO_LOGIN_VANITY_URL``
      - ``AM``
      - Calling an SSO-OIDC operation as part of the SSO login flow, where the ``sso_start_url`` was resolved from a customer vanity URL to an AWS-owned endpoint.
    * - ``S3_CUSTOM_PART_SIZE``
      - ``AX``
      - The S3 client was configured with a non-default part size.
    * - ``S3_CUSTOM_THROUGHPUT``
      - ``AY``
      - The S3 client was configured with a non-default throughput target.
    * - ``S3_CUSTOM_MEMORY_LIMIT``
      - ``AZ``
      - The S3 client was configured with a non-default memory pool size.
    * - ``S3_ON_EC2``
      - ``Aa``
      - The S3 client detected that it is running on an EC2 instance.
    * - ``S3_FILE_PATH``
      - ``Ab``
      - An operation used a file path rather than a streaming body.
    * - ``DYNAMODB_MAPPER_V2``
      - ``Ac``
      - An operation called using an alternative DynamoDB high level library.
    * - ``S3_TRANSFER_CLASSIC_EXPLICIT``
      - ``Ad``
      - An operation called using the classic S3 Transfer Manager (explicit).
    * - ``S3_TRANSFER_CRT_EXPLICIT``
      - ``Ae``
      - An operation called using the CRT S3 Transfer Manager (explicit).
    * - ``S3_TRANSFER_CLASSIC_AUTO``
      - ``Af``
      - An operation called using the classic S3 Transfer Manager (auto-resolved).
    * - ``S3_TRANSFER_CRT_AUTO``
      - ``Ag``
      - An operation called using the CRT S3 Transfer Manager (auto-resolved).
    * - ``S3_REGION_REDIRECT``
      - ``Ah``
      - An S3 request was sent to a new region after an automatic redirect.
    * - ``S3_TRANSFER_DIRECT_IO``
      - ``Ai``
      - An operation called using an S3 transfer manager with direct file I/O (for example ``O_DIRECT`` on Linux).


.. _RFC 9110 section 10.1.5: https://www.rfc-editor.org/rfc/rfc9110#section-10.1.5
.. _RFC 5234: https://www.rfc-editor.org/rfc/rfc5234

Test cases
==========

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `user-agent-2.1-business-metrics-encoding-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/user-agent-2.1-business-metrics-encoding-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/user-agent-2.1-business-metrics-encoding-tests.schema.json>`__:
  Vectors for business metric values and for the comma separated list in the m
  section of the User-Agent header. 19 tests.
* `user-agent-2.1-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/user-agent-2.1-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/user-agent-2.1-tests.schema.json>`__:
  Cases for the User-Agent header in the 2.1 format, with the m business metrics
  section in place of ft and cfg, and for the application ID. 5 tests.
