.. _aws-client-customizations-defaults-modes:

==============
Defaults modes
==============

A defaults mode selects a predefined set of recommended default values for
the configuration options of an AWS client, such as timeouts, the retry mode,
and how the client resolves the AWS STS and AWS S3 endpoints for
``us-east-1``. A customer picks a mode, and the client resolves the default of
each option from that mode. New recommended settings reach customers who use a
mode without code changes.


---------------------------
Defaults mode configuration
---------------------------

The following modes exist. More modes can be added in the future.

``legacy``
    The defaults that the client used before defaults modes existed. These
    defaults vary per client.

``standard``
    Recommended defaults without optimization for the execution environment.

``cross-region``
    For applications that call AWS services in a different AWS Region than the
    one that the application runs in.

``in-region``
    For applications that call AWS services from within the same AWS Region that
    the application runs in.

``mobile``
    For mobile applications.

``auto``
    An experimental mode that builds on ``standard``. The client inspects the
    execution environment, which can include a query to the AWS EC2 instance
    metadata service, and applies the mode that suits it. The section on auto
    mode below describes the algorithm.

A client SHOULD take the list of supported modes from its mode definitions (see
the section on mode definitions below) instead of hard-coding it.

.. list-table::
    :header-rows: 1
    :widths: 25 20 20 35

    * - Environment variable
      - Configuration file key
      - Default
      - Values
    * - ``AWS_DEFAULTS_MODE``
      - ``defaults_mode``
      - ``legacy``
      - The supported modes

Values are case-insensitive. A client MUST fail with an error if the configured
value is not a supported mode. A new major version of a client SHOULD default
to ``standard``.

A client resolves the mode from the following sources. The first source that
defines a value wins:

1. Client configuration in code.
2. The ``AWS_DEFAULTS_MODE`` environment variable.
3. The ``defaults_mode`` key of the selected profile in the shared
   configuration files.

A client MAY support additional language-specific sources, such as Java system
properties.

.. list-table::
    :header-rows: 1
    :widths: 25 25 25 25

    * - Client configuration
      - Environment variable
      - Configuration file
      - Resolved mode
    * - ``standard``
      - ``in-region``
      - ``mobile``
      - ``standard``
    * - unset
      - ``in-region``
      - ``cross-region``
      - ``in-region``
    * - unset
      - unset
      - ``cross-region``
      - ``cross-region``
    * - unset
      - unset
      - ``StAnDArD``
      - ``standard``
    * - unset
      - unset
      - ``random``
      - Error
    * - unset
      - unset
      - unset
      - ``legacy`` in existing clients, ``standard`` in new major versions


----------------
Mode definitions
----------------

A client resolves the default value of each option from definitions with the
structure below. A client SHOULD load the definitions at build time and
generate the mapping into static code. A client MUST NOT provide a supported
way for customers to supply or modify the definitions.

For any option that the definitions do not specify, a client MUST continue to
use its existing default. If a client does not support an option, it MUST omit
that option.

The definitions are a JSON object with the following members:

``version`` (string, required)
    The version of the definitions.

``base`` (required)
    The default value of each option. The values are the lowest defaults that
    any mode applies. The members are:

    * ``retryMode`` (string): The retry mode.
    * ``stsRegionalEndpoints`` (string): How the client resolves the AWS STS
      endpoint for ``us-east-1``. The values are ``regional`` and ``legacy``.
    * ``s3UsEast1RegionalEndpoints`` (string): How the client resolves the
      AWS S3 endpoint for ``us-east-1``. The values are ``regional`` and
      ``legacy``.
    * ``connectTimeoutInMillis`` (integer): The time after which a client gives
      up on an initial connect attempt that has not completed its handshake,
      and fails the operation.
    * ``tlsNegotiationTimeoutInMillis`` (integer): The upper limit on the time
      that a TLS handshake takes, from the time the client sends the client
      hello message to the time the client and server have negotiated ciphers
      and exchanged keys.
    * ``timeToFirstByteTimeoutInMillis`` (integer): How long a client waits to
      read the first byte over an established connection after it writes the
      request, before it times out.
    * ``httpRequestTimeoutInMillis`` (integer): The time between the first byte
      sent over an established connection and the last byte received from the
      service. If the client does not receive the response by then, the request
      times out.
    * ``socketReadTimeoutInMillis`` (integer): The longest time that a client
      waits for more data on an established connection before it fails the
      request. Unlike ``httpRequestTimeoutInMillis``, which bounds the whole
      response, this timeout restarts each time data arrives. A slow response
      continues as long as bytes keep arriving.
    * ``maxConnectionsPerHost`` (integer): The maximum number of concurrent
      connections that a client opens to a single host. A request beyond this
      limit waits for a connection in use to return to the pool.

``modes`` (required)
    A map from a mode name to the modifications that the mode applies to
    ``base``. A modification maps an option name to one modifier. An option has
    at most one modifier in a mode. A modifier is a union of the following
    members:

    * ``multiply`` (float): A factor to multiply the value of the option in
      ``base`` by.
    * ``add`` (integer): A number to add to the value of the option in
      ``base``.
    * ``override`` (string or integer): A value that replaces the value of the
      option in ``base``. The type depends on the option.

``documentation`` (required)
    Documentation for modes and options. ``modes`` maps each mode name to its
    documentation. ``configuration`` maps each option in ``base`` to its
    documentation.

The ``modes`` map does not contain ``legacy`` or ``auto``. ``legacy`` uses the
existing defaults of the client, and ``auto`` resolves to another mode.

The AWS definitions set ``stsRegionalEndpoints`` and
``s3UsEast1RegionalEndpoints`` to ``regional`` in ``base``, and no mode
modifies them. As a result, ``standard``, ``in-region``, ``cross-region``, and
``mobile`` all resolve both options to ``regional``. ``legacy`` resolves both
options to the existing default of the client, which can be ``legacy`` or
``regional``. ``auto`` resolves both options from the mode that it selects. A
client that always resolves the ``us-east-1`` endpoint of a service to the
regional endpoint, and so does not support the corresponding option, MUST omit
it.

The following example uses illustrative values:

.. code-block:: json

    {
        "version": 1,
        "base": {
            "retryMode": "standard",
            "stsRegionalEndpoints": "regional",
            "s3UsEast1RegionalEndpoints": "regional",
            "connectTimeoutInMillis": 1100,
            "tlsNegotiationTimeoutInMillis": 1100,
            "socketReadTimeoutInMillis": 11000,
            "maxConnectionsPerHost": 110
        },
        "modes": {
            "standard": {
                "connectTimeoutInMillis": {"multiply": 2.8},
                "tlsNegotiationTimeoutInMillis": {"multiply": 2.8}
            },
            "in-region": {
                "connectTimeoutInMillis": {"multiply": 1},
                "tlsNegotiationTimeoutInMillis": {"multiply": 1}
            },
            "cross-region": {
                "connectTimeoutInMillis": {"multiply": 2.8},
                "tlsNegotiationTimeoutInMillis": {"multiply": 2.8}
            },
            "mobile": {
                "connectTimeoutInMillis": {"override": 10000},
                "tlsNegotiationTimeoutInMillis": {"override": 10000}
            }
        },
        "documentation": {
            "modes": {
                "standard": "Recommended defaults for most applications.",
                "in-region": "Defaults for calls within the same region.",
                "cross-region": "Defaults for calls to another region.",
                "mobile": "Defaults for mobile applications.",
                "auto": "Selects a mode from the execution environment.",
                "legacy": "The defaults from before defaults modes."
            },
            "configuration": {
                "retryMode": "The retry mode.",
                "stsRegionalEndpoints": "The AWS STS endpoint for us-east-1.",
                "s3UsEast1RegionalEndpoints": "The AWS S3 endpoint for us-east-1.",
                "connectTimeoutInMillis": "The connect timeout.",
                "tlsNegotiationTimeoutInMillis": "The TLS negotiation timeout.",
                "socketReadTimeoutInMillis": "The socket read timeout.",
                "maxConnectionsPerHost": "The connection limit for one host."
            }
        }
    }

A client builds its resolver from the definitions as follows:

1. For each entry in ``modes``:

   1. Copy the options of ``base`` as the defaults of the mode.
   2. Apply the modifier of each option that the mode lists.

      * ``multiply``: Multiply the value of the option in ``base`` by the
        factor. How the client rounds the result is implementation-specific.
      * ``add``: Add the number to the value of the option in ``base``.
      * ``override``: Set the option to the value of the modifier.

      A client SHOULD raise an error if a mode has more than one modifier for
      an option.

2. Attach the documentation of each mode and each option from ``documentation``.

To resolve defaults, a client looks up the mapping of the selected mode and
applies its values. With the example definitions and the following
configuration file, the resolved defaults for an AWS S3 client are a connect
timeout of 1100 ms, a TLS negotiation timeout of 1100 ms, and the regional
endpoint for ``us-east-1``:

.. code-block:: ini

    [default]
    defaults_mode = in-region

The following table shows the defaults that the example definitions resolve for
each mode. A client rounds a multiplied value as it chooses. The example values
are exact.

.. list-table::
    :header-rows: 1
    :widths: 16 14 14 14 14 14 14

    * - Mode
      - Connect timeout (ms)
      - TLS negotiation timeout (ms)
      - ``retryMode``
      - ``stsRegionalEndpoints``
      - ``s3UsEast1RegionalEndpoints``
      - Other options
    * - ``standard``
      - 3080
      - 3080
      - ``standard``
      - ``regional``
      - ``regional``
      - From ``base``
    * - ``in-region``
      - 1100
      - 1100
      - ``standard``
      - ``regional``
      - ``regional``
      - From ``base``
    * - ``cross-region``
      - 3080
      - 3080
      - ``standard``
      - ``regional``
      - ``regional``
      - From ``base``
    * - ``mobile``
      - 10000
      - 10000
      - ``standard``
      - ``regional``
      - ``regional``
      - From ``base``
    * - ``legacy``
      - Existing default
      - Existing default
      - Existing default
      - Existing default
      - Existing default
      - Existing default


---------
Auto mode
---------

When the mode is ``auto``, a client MUST inspect its environment to find out the
execution runtime and the AWS Region that the application runs in, and then pick
the mode to apply. A client MUST NOT inspect the execution environment more than
once per client. A client SHOULD evaluate the mode after it has resolved the
region that it is configured with.

1. If the application runs on a mobile device, the mode is ``mobile``. A client
   can determine this from the operating system name, by checking whether it
   matches a common mobile operating system such as iOS, Android, or Windows
   Phone. If the client cannot determine this, it continues with the next step.
2. If the ``AWS_EXECUTION_ENV`` environment variable is set and not empty, the
   application runs in an AWS service environment, and the client trusts the
   region environment variables. The client reads ``AWS_REGION``. If
   ``AWS_REGION`` is not set or is empty, the client reads
   ``AWS_DEFAULT_REGION``.
3. If the client has not determined the region and the
   ``AWS_EC2_METADATA_DISABLED`` environment variable is not ``true``, the
   client queries the AWS EC2 instance metadata service for the region of the
   instance. The client MUST use IMDSv2, which means that it MUST fetch the
   session token before the query. The path of the query is
   ``/latest/meta-data/placement/region``. If the query fails, the client has not
   determined the region and does not fail.
4. If the client determined the region, compare it with the region that the
   client resolved. If they are the same, the mode is ``in-region``. If they
   differ, the mode is ``cross-region``.
5. If the client could not determine the region, the mode is ``standard``.

The client queries the instance metadata service only when the environment
variables did not provide a region. A client SHOULD NOT retry the query, and
SHOULD cache the region, so that the query does not add latency to every client
creation. Outside of AWS EC2, the query can add latency to client creation
until it fails. A customer who needs a predictable start-up time can set the
mode explicitly.

The following table shows the mode that a client selects for each combination of
inputs. The ``Client region`` column is the region that the client resolved.

.. list-table::
    :header-rows: 1
    :widths: 11 15 11 11 12 14 13 13

    * - Operating system
      - ``AWS_EXECUTION_ENV``
      - ``AWS_REGION``
      - ``AWS_DEFAULT_REGION``
      - ``AWS_EC2_METADATA_DISABLED``
      - Region from instance metadata
      - Client region
      - Resolved mode
    * - Mobile
      - ``AWS_Lambda_java8``
      - ``us-east-1``
      - Unset
      - Unset
      - Not queried
      - ``us-east-1``
      - ``mobile``
    * - Not mobile
      - ``AWS_Lambda_java8``
      - ``us-east-1``
      - Unset
      - Unset
      - Not queried
      - ``us-east-1``
      - ``in-region``
    * - Not mobile
      - ``AWS_Lambda_java8``
      - Unset
      - ``us-west-2``
      - Unset
      - Not queried
      - ``us-east-1``
      - ``cross-region``
    * - Not mobile
      - ``AWS_Lambda_java8``
      - Unset
      - Unset
      - Unset
      - ``us-west-2``
      - ``us-east-1``
      - ``cross-region``
    * - Not mobile
      - Unset
      - ``us-east-1``
      - Unset
      - Unset
      - ``us-east-1``
      - ``us-east-1``
      - ``in-region``
    * - Not mobile
      - Unset
      - Unset
      - Unset
      - ``false``
      - ``us-west-2``
      - ``us-east-1``
      - ``cross-region``
    * - Not mobile
      - Unset
      - Unset
      - Unset
      - ``false``
      - Connect timeout
      - ``us-west-2``
      - ``standard``
    * - Not mobile
      - Unset
      - Unset
      - Unset
      - ``true``
      - Not queried
      - ``us-west-2``
      - ``standard``

Detection is heuristic and does not guarantee an accurate result.


-----------------------
Backwards compatibility
-----------------------

The values that a mode provides can change over time. A new version of a client
can provide different values for the same mode, so that customers who use a mode
get the recommended settings. A client MUST state this in its documentation and
MUST encourage customers to test their applications before they upgrade the
client.


-----------------------------
Precedence of resolved values
-----------------------------

A client resolves each option that a mode defines independently, using the
first value that is present in this order:

1. A value that the customer set explicitly:

   1. Client configuration in code, at the client or request level.
   2. An environment variable.
   3. A shared configuration file.

2. The value that the defaults mode provides.
3. The legacy default of the client.

This order applies to ``stsRegionalEndpoints`` and ``s3UsEast1RegionalEndpoints``
as well. An explicit setting of one of these options takes precedence over the
value that the mode provides.

The following table shows the resolved value of the connect timeout:

.. list-table::
    :header-rows: 1
    :widths: 25 25 25 25

    * - Client configuration in code
      - Defaults mode value
      - Legacy default
      - Resolved value
    * - 1 s
      - 600 ms
      - 10 s
      - 1 s
    * - Not set
      - 2 s
      - 10 s
      - 2 s
    * - Not set
      - Not set
      - 1 s
      - 1 s

----------
Test cases
----------

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `defaults-modes-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/defaults-modes-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/defaults-modes-tests.schema.json>`__:
  Resolution of the defaults mode, the option defaults each mode provides, auto
  mode detection, and the precedence of resolved option values. 24 tests.
