.. _aws-identity-resolvers-default-chain:

=====================================
AWS Default Credential Provider Chain
=====================================

The AWS default credential provider chain is the ordered list of locations and
resolvers that an AWS client searches for credentials when the caller does not
configure a credentials source. The chain mechanism itself, including how a
resolver reports that it has no credentials and how the client moves on to the
next one, is specified in :ref:`sigv4-identity-resolvers-chain`. This page
specifies the AWS order, the AWS-specific precedence rules, and the names of
AWS credential providers.


Chain order
-----------

The client MUST search the locations in the order of the table below. A
location that the client does not support is ignored. Clients that already
ship, and are generally available, SHOULD NOT change the order of their chain
because that can break callers. New clients and new major versions of a client
MUST follow this order.

.. list-table::
    :header-rows: 1
    :widths: 8 24 40 28

    * - Priority
      - Location
      - Description
      - Configuration
    * - 1
      - Code: credentials
      - Credentials configured in code, in command line parameters, on a
        session object, or on the client instance.
      - None
    * - 2
      - JVM system properties: credentials
      - Credentials from JVM system properties. The session token is used if
        available. Applies to clients that run on the JVM.
      - ``aws.accessKeyId``, ``aws.secretAccessKey``, ``aws.sessionToken``,
        ``aws.accountId``
    * - 3
      - Environment variables: credentials
      - Credentials from environment variables. The session token is used if
        available. See :ref:`environment credentials
        <sigv4-identity-resolvers-environment>`.
      - ``AWS_ACCESS_KEY_ID``, ``AWS_SECRET_ACCESS_KEY``,
        ``AWS_SESSION_TOKEN``, ``AWS_ACCOUNT_ID``
    * - 4
      - Environment variables: web identity token and STS
      - A web identity token from environment variables. See :ref:`web identity
        <aws-identity-resolvers-web-identity>`.
      - ``AWS_WEB_IDENTITY_TOKEN_FILE``, ``AWS_ROLE_ARN``
    * - 5
      - Profile: credentials
      - Credentials from a profile in the shared configuration files. The
        session token is used if available. See :ref:`profile credentials
        <sigv4-identity-resolvers-profile>`.
      - ``~/.aws/config``, ``~/.aws/credentials``
    * - 6
      - Profile: assume role with source profile
      - An IAM role from a profile, with credentials from another profile. See
        :ref:`assume role <aws-identity-resolvers-assume-role>`.
      - ``role_arn``, ``source_profile``
    * - 7
      - Profile: assume role with named provider
      - An IAM role from a profile, with credentials from a named credential
        provider. See :ref:`assume role <aws-identity-resolvers-assume-role>`.
      - ``role_arn``, ``credential_source``
    * - 8
      - Profile: web identity token and STS
      - A web identity token from a profile. See :ref:`web identity
        <aws-identity-resolvers-web-identity>`.
      - ``web_identity_token_file``, ``role_arn``
    * - 9
      - Profile: SSO role credentials
      - An IAM Identity Center session from a profile. See :ref:`SSO
        <aws-identity-resolvers-sso>`.
      - ``sso_session``, ``sso_account_id``, ``sso_role_name``
    * - 10
      - Profile: legacy SSO
      - An IAM Identity Center session from a profile that uses the legacy
        format without ``sso_session``. New clients and new major versions
        SHOULD NOT support it. See :ref:`SSO <aws-identity-resolvers-sso>`.
      - ``sso_start_url``, ``sso_region``, ``sso_account_id``,
        ``sso_role_name``
    * - 11
      - Profile: login
      - An AWS Sign-In login session from a profile. See :ref:`login session
        <aws-identity-resolvers-login>`.
      - ``login_session``
    * - 12
      - Profile: process
      - The output of an external process that a profile names. See
        :ref:`process credentials <sigv4-identity-resolvers-process>`.
      - ``credential_process``
    * - 13
      - Boto 2 configuration file
      - The credentials section of the boto2 configuration file. Applies to
        clients that support boto2 configuration.
      - None
    * - 14
      - Windows AWS SDK store
      - A profile in the AWS SDK store on Windows. Applies to clients that
        support this store.
      - None
    * - 15
      - HTTP, ECS, or container
      - An HTTP or HTTPS endpoint, typically provided by a container service
        such as AWS ECS. See :ref:`HTTP credentials
        <sigv4-identity-resolvers-http>`.
      - ``AWS_CONTAINER_CREDENTIALS_RELATIVE_URI``,
        ``AWS_CONTAINER_CREDENTIALS_FULL_URI``
    * - 16
      - IMDS, EC2
      - The EC2 Instance Metadata Service. See :ref:`IMDS
        <aws-identity-resolvers-imds>`.
      - ``AWS_EC2_METADATA_DISABLED``

Profile credentials, assume role, web identity, SSO, login, and process
locations (priorities 5 to 12) all read profiles from the shared configuration
files. A single profile can name more than one of them, and the order in the
table decides which one the client uses.

When the client assumes a role with a source profile (priority 6), the source
profile MUST contain credentials. The client SHOULD search the source profile
in the same order as the chain, but it considers only the locations at
priorities 5 to 11.


Disabled locations
~~~~~~~~~~~~~~~~~~

If configuration disables a location or makes it unavailable, the client MUST
ignore the location and move on to the next one. For example, a location is
unavailable when the ``AWS_WEB_IDENTITY_TOKEN_FILE`` environment variable
required for web identity is not set, or when the environment variables that
hold static credentials are not set.


Configuration files
~~~~~~~~~~~~~~~~~~~

A client that reads ``~/.aws/config`` and ``~/.aws/credentials`` separately
SHOULD merge the profiles and properties of both files, according to the rules
for the shared configuration files. A profile that is duplicated across files
has its properties merged.

A client that lets the caller specify the location of a file MUST read only the
specified location. It MUST NOT merge properties or profiles from other
locations when a specific file is configured.


Business metrics
~~~~~~~~~~~~~~~~

The client MUST record a business metric for each credentials location and
resolver that it uses, and report the metrics in the user agent. See
:ref:`aws-client-customizations-user-agent`. The following rules apply.

* The metrics MUST appear in the order in which the client used the locations
  and resolvers, and MUST NOT repeat.
* If resolution fails at any step for a location, the client MUST remove the
  metrics that belong to that location before it moves to the next location.
* A service call that the client makes during credentials resolution, such as
  ``AssumeRole``, MUST include the metrics that were recorded up to that point.
* A client that does not support the metric for a location skips that metric.

For example, with this profile the client resolves the credentials of
``B`` first, and records the source profile and the profile credentials
metrics. The ``AssumeRole`` call carries those two metrics. After a successful
role assumption, the metric for assuming a role with a source profile is added,
and the operation that the caller invoked carries all three. If the
``AssumeRole`` call fails, the client removes the first two metrics before it
tries the next location.

.. code-block:: ini

    [profile A]
    role_arn = arn:aws:iam::123456789:role/RoleA
    source_profile = B

    [profile B]
    aws_access_key_id = abc123
    aws_secret_access_key = def456


Credential provider names
-------------------------

Each AWS credential provider has a canonical name. Features that refer to a
provider without naming a client class use the name, such as the
``credential_source`` setting of a profile that assumes a role.

Clients MUST NOT use a name in this table for a provider whose behavior is
inconsistent with the provider that the name denotes. A client is not required
to implement every provider in the table.

.. list-table::
    :header-rows: 1
    :widths: 50 50

    * - Credential provider
      - Canonical name
    * - Boto2 config file
      - ``Boto2Config``
    * - Cognito Identity
      - ``CognitoIdentity``
    * - Config file
      - ``SharedConfig``
    * - Credentials file
      - ``SharedCredentials``
    * - EC2 config file
      - ``Ec2Config``
    * - ECS container
      - ``EcsContainer``
    * - EC2 Instance Metadata
      - ``Ec2InstanceMetadata``
    * - Environment variables
      - ``Environment``
    * - Java classpath properties
      - ``JavaClasspathProperties``
    * - Java system properties
      - ``JavaSystemProperties``
    * - .NET app config
      - ``DotNetAppConfig``
    * - .NET encrypted store
      - ``DotNetEncryptedStore``
    * - STS federated user
      - ``StsFederation``
    * - Login
      - ``Login``

Names are matched case-insensitively. Clients SHOULD document and use the
casing in the table. Clients MUST NOT accept other transformations of a name,
such as snake case.

Custom provider names
~~~~~~~~~~~~~~~~~~~~~

A client that lets callers implement their own credential providers MUST let
callers register a canonical name for them. Clients MUST NOT allow a caller to
override the name of a built-in provider. Doing so can pose a security risk.

Clients MUST document that custom provider names SHOULD use the prefix
``custom``, so that adding a built-in provider later does not break an
existing caller. Clients MAY enforce the prefix.

Test cases
----------

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `credential-chain-precedence-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/credential-chain-precedence-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/credential-chain-precedence-tests.schema.json>`__:
  Credential provider chain precedence cases. 19 tests.
