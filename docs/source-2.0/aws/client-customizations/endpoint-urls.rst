.. _aws-client-customizations-endpoint-urls:

=============
Endpoint URLs
=============

An AWS client reads a custom endpoint URL from environment variables and from
the shared configuration file. A URL can apply to every AWS service or to one
AWS service. This lets a user point a client at a local or private endpoint,
such as a local development endpoint or a VPC endpoint, without code changes,
and switch between endpoints for testing and production.


-----------
Definitions
-----------

AWS service identifier
    The identifier that a client uses to refer to an AWS service across clients
    and in user-facing features, also called the service ID. It is the value of
    the ``sdkId`` property of the :ref:`aws.api#service-trait`, for example
    ``DynamoDB`` or ``Elastic Beanstalk``. The identifier is unique across AWS
    services, and it stays unique after a client removes its spaces and converts
    it to lower case. It does not change once the service is released. The
    environment variable names and ``services`` section names below derive from
    it.

Endpoint URL
    A URL that a client sends requests to. An endpoint URL MUST contain at least
    a scheme and a host. An endpoint URL MAY contain a path with one or more
    segments.


---------------------
Environment variables
---------------------

A client MUST read a custom endpoint URL from environment variables:

``AWS_ENDPOINT_URL``
    Sets the endpoint URL for requests to every service.

``AWS_ENDPOINT_URL_<SERVICE>``
    Sets the endpoint URL for requests to one service.

``<SERVICE>`` is the AWS service identifier with every space replaced by an
underscore and every letter converted to upper case. There MUST be a one-to-one
mapping between service clients and environment variable names. The value of
the variable is the endpoint URL.

The following example sets the endpoint URL for every service:

.. code-block:: sh

    export AWS_ENDPOINT_URL=http://localhost:4567

The service identifier of AWS DynamoDB is ``DynamoDB``. This example sets the
endpoint URL for DynamoDB only:

.. code-block:: sh

    export AWS_ENDPOINT_URL_DYNAMODB=http://localhost:5678

The service identifier of AWS Elastic Beanstalk is ``Elastic Beanstalk``, so the
variable name contains an underscore:

.. code-block:: sh

    export AWS_ENDPOINT_URL_ELASTIC_BEANSTALK=http://localhost:5567

A service-specific variable MUST override ``AWS_ENDPOINT_URL``. With the
following environment, a client MUST use ``http://localhost:5567`` for
DynamoDB:

.. code-block:: sh

    export AWS_ENDPOINT_URL=http://localhost:4567
    export AWS_ENDPOINT_URL_DYNAMODB=http://localhost:5567


-------------------------
Shared configuration file
-------------------------

A profile that sets a custom endpoint URL has the following form:

.. code-block:: ini

    [profile profile-with-services]
    services = dev
    endpoint_url = http://localhost:5567

    [services dev]
    dynamodb =
      endpoint_url = http://localhost:8000


Global endpoint URL
===================

A client MUST read a global endpoint URL from the ``endpoint_url`` property of a
profile. It sets the endpoint URL for requests to every service. It MUST behave
identically to ``AWS_ENDPOINT_URL``.

.. code-block:: ini

    [profile dev-global]
    endpoint_url = http://localhost:4567


Service-specific endpoint URLs
==============================

A profile references a ``services`` section through its ``services`` property.
The syntax of the section is defined in :ref:`aws-client-customizations-config-files`. If
the profile has a ``services`` property, a client MUST use the referenced
section to set endpoint URLs. If the referenced section is not present in the
configuration file, a client MUST raise an error that the section does not
exist.

A ``services`` section contains sub-properties for individual services. The name
of the property that holds a service's sub-properties has the form
``<service> =``. ``<service>`` is the AWS service identifier with every space
replaced by an underscore and every letter converted to lower case. There MUST
be a one-to-one mapping between service clients and these property names.

A client MUST read the service-specific endpoint URL from the ``endpoint_url``
sub-property of the service's property. It MUST behave identically to
``AWS_ENDPOINT_URL_<SERVICE>``.

A client MUST NOT read a global endpoint URL from a ``services`` section. A
client MUST NOT read an ``endpoint_url`` property from a sub-property of a
profile.

The service identifier of AWS DynamoDB is ``DynamoDB``, so the property name
is ``dynamodb``:

.. code-block:: ini

    [services dynamodb-local]
    dynamodb =
      endpoint_url = http://localhost:8000

    [profile dev-dynamodb]
    services = dynamodb-local

A profile can combine a service-specific endpoint URL with a global one:

.. code-block:: ini

    [services dynamodb-and-global]
    dynamodb =
      endpoint_url = http://localhost:8000

    [profile dev-dynamodb-and-global]
    endpoint_url = http://localhost:1234
    services = dynamodb-and-global

A single ``services`` section can configure more than one service. The service
identifier ``Elastic Beanstalk`` gives the property name ``elastic_beanstalk``:

.. code-block:: ini

    [services testing-dynamodb-and-eb]
    dynamodb =
      endpoint_url = http://localhost:4567
    elastic_beanstalk =
      endpoint_url = http://localhost:8000

    [profile dev]
    services = testing-dynamodb-and-eb

Several profiles can reference the same ``services`` section while they differ
in other properties:

.. code-block:: ini

    [services testing-dynamodb]
    dynamodb =
      endpoint_url = https://localhost:4567

    [profile testing-json]
    output = json
    services = testing-dynamodb

    [profile testing-text]
    output = text
    services = testing-dynamodb

A client MUST ignore a global endpoint URL in a ``services`` section. In the
following example, a client MUST NOT use the ``endpoint_url`` of
``bad-service-definition``, and resolution MUST continue until it finds an
endpoint URL:

.. code-block:: ini

    [profile testing]
    services = bad-service-definition

    [services bad-service-definition]
    endpoint_url = http://do-not-use.example.com/

A client MUST ignore an ``endpoint_url`` in a sub-property of a profile. In the
following example, a client MUST NOT use the ``endpoint_url`` of the ``s3``
sub-property, and resolution MUST continue until it finds an endpoint URL:

.. code-block:: ini

    [profile bad-profile]
    region = us-west-2
    s3 =
      endpoint_url = http://localhost:9000/


----------------
Resolution order
----------------

A client MUST treat an endpoint URL that comes from an environment variable or
the configuration file the same way as an endpoint URL that code passes when it
constructs a client. A client MUST resolve a configured endpoint URL with the
following precedence, from highest to lowest:

1. The value that code provides, through a client configuration option or, in a
   command-line tool, a command-line parameter such as the ``--endpoint-url``
   parameter of the AWS CLI.
2. The service-specific environment variable, ``AWS_ENDPOINT_URL_<SERVICE>``.
3. The global environment variable, ``AWS_ENDPOINT_URL``.
4. The service-specific ``endpoint_url`` from the ``services`` section that the
   selected profile references.
5. The global ``endpoint_url`` property of the selected profile.
6. The value that the client resolves without an explicit endpoint URL.

If an environment variable or a profile property is not set or has an empty
value, resolution continues with the next step. A client uses a non-empty value
according to the endpoint configuration logic that the client already has for
values from code.


---------------------------------------
Profiles that reference another profile
---------------------------------------

If a profile gets its credentials from another profile, for example through the
``source_profile`` property of IAM role assumption (see
:ref:`aws-identity-resolvers-assume-role`), a client MUST read the ``services``
section from the profile that the user selected. It MUST NOT read the endpoint URL
configuration of the profiles that the selected profile references.

.. code-block:: ini

    [profile A]
    credential_source = Ec2InstanceMetadata
    endpoint_url = https://profile-a-endpoint.example.com/

    [profile B]
    source_profile = A
    role_arn = arn:aws:iam::123456789012:role/roleB
    services = profileB

    [services profileB]
    ec2 =
      endpoint_url = https://profile-b-ec2-endpoint.example.com

If the user selects profile ``B`` and calls EC2, the endpoint URL MUST be
``https://profile-b-ec2-endpoint.example.com``. If the user selects profile
``B`` and calls any other service, the endpoint URL MUST be the one that the
client resolves as if no endpoint URL was configured. It MUST NOT be the global
endpoint URL of profile ``A``.


---------------------------------
Ignoring configured endpoint URLs
---------------------------------

A client MUST support an option that disables the configured endpoint URLs. A
client resolves the option with the standard resolution logic of
:ref:`client-configuration-values`: client configuration, environment variable,
and shared configuration file. The names of the option are:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Source
      - Name
    * - Client configuration
      - ``ignore_configured_endpoint_urls``, spelled according to the naming
        conventions of the language
    * - Environment variable
      - ``AWS_IGNORE_CONFIGURED_ENDPOINT_URLS``
    * - Configuration file
      - ``ignore_configured_endpoint_urls``

The default value MUST be ``false``. With ``false``, a client uses the endpoint
URLs from environment variables and the configuration file. With ``true``, a
client MUST NOT read any configuration option from an environment variable or
the configuration file to set an endpoint URL. Setting the option to ``true``
MUST NOT change how an endpoint URL that code passes to the client constructor
behaves.

.. code-block:: sh

    export AWS_IGNORE_CONFIGURED_ENDPOINT_URLS=true

.. code-block:: ini

    [profile default]
    region = us-west-2
    ignore_configured_endpoint_urls = true


-----------------------------
Service identifiers and names
-----------------------------

A client SHOULD publish the AWS service identifiers, the environment variable
names, and the configuration section names that it uses, on its documentation
site. A client MAY provide an operation that returns the list of AWS service
identifiers or validates the names of environment variables or configuration
file properties.


---------------------
Debugging and logging
---------------------

A client MUST give users a way to determine where the configured endpoint URL
came from. A client that writes log output MUST NOT write messages that contain
the configured endpoint URL at any level above trace, which is the most verbose
level of the language.

----------
Test cases
----------

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `endpoint-url-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/endpoint-url-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/endpoint-url-tests.schema.json>`__:
  Environment variable and services section names derived from service IDs,
  endpoint URLs read from environment variables and the shared configuration
  file, the resolution order, and the option that ignores configured endpoint
  URLs. 56 tests.
