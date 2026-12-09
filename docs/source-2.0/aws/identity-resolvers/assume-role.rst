.. _aws-identity-resolvers-assume-role:

=======================
Assume role credentials
=======================

The assume role resolver obtains temporary AWS credentials by calling the AWS
Security Token Service (STS) ``AssumeRole`` operation with a set of source
credentials. It is a sigv4 identity resolver (see
:ref:`sigv4 identity resolvers <sigv4-identity-resolvers>`) that is configured
in a profile of the :ref:`config files <aws-client-customizations-config-files>`.

The source credentials come from one of two places:

* Another profile, named by ``source_profile``. That profile can itself assume
  a role, which allows role assumption to be chained.
* A named credential source, selected by ``credential_source``. This allows
  AWS EC2 instance metadata, container credentials, or environment
  variables to be the source of the credentials used to assume the role.


.. _aws-identity-resolvers-assume-role-config:

Profile configuration
=====================

A profile that assumes a role uses the following keys.

.. list-table::
    :header-rows: 1
    :widths: 20 12 68

    * - Key
      - Required
      - Description
    * - ``role_arn``
      - Yes
      - The ARN of the role to assume. Sent as ``RoleArn``.
    * - ``source_profile``
      - One of ``source_profile`` or ``credential_source``
      - The name of a profile that provides the credentials used to call
        ``AssumeRole``.
    * - ``credential_source``
      - One of ``source_profile`` or ``credential_source``
      - The name of a provider that supplies the credentials used to call
        ``AssumeRole``. See :ref:`aws-identity-resolvers-assume-role-credential-source`.
    * - ``role_session_name``
      - No
      - The session name. Sent as ``RoleSessionName``.
    * - ``external_id``
      - No
      - The external ID to present to the role's trust policy. Sent as
        ``ExternalId``.
    * - ``mfa_serial``
      - No
      - The serial number or ARN of the MFA device associated with the caller.
        See :ref:`aws-identity-resolvers-assume-role-mfa`.

.. code-block:: ini

    [profile assume-role]
    role_arn = arn:aws:iam::123456789:role/MyRole
    source_profile = assume-creds

    [profile assume-creds]
    aws_access_key_id = abc123
    aws_secret_access_key = def456

A profile that contains ``role_arn`` and ``web_identity_token_file`` is
resolved by the :ref:`web identity resolver <aws-identity-resolvers-web-identity>`
instead.

A client MUST return an error in each of the following cases:

* The profile sets ``credential_source`` without ``role_arn``.
* The profile sets ``role_arn`` and neither ``source_profile`` nor
  ``credential_source``.

A client SHOULD return an error when a profile sets both ``source_profile`` and
``credential_source``.

When ``role_arn`` and ``source_profile`` are present, the client resolves the
source credentials as described in
:ref:`aws-identity-resolvers-assume-role-source-profile`. It then creates an
STS client that signs with those credentials and calls ``AssumeRole`` with the
values from the profile. The returned temporary credentials and their
expiration time are the result of the resolver.


.. _aws-identity-resolvers-assume-role-credential-source:

Credential source
=================

``credential_source`` tells the client where to obtain the credentials used for
the ``AssumeRole`` call, without naming another profile.

.. code-block:: ini

    [profile assume-role]
    role_arn = arn:aws:iam::123456789:role/MyRole
    credential_source = Ec2InstanceMetadata

A client MUST support the following values. Each value selects the matching
resolver, and the credentials it returns are used as the source credentials.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Value
      - Credential source
    * - ``Ec2InstanceMetadata``
      - The :ref:`AWS EC2 instance metadata resolver <aws-identity-resolvers-imds>`.
    * - ``EcsContainer``
      - The :ref:`container (HTTP) credentials resolver <sigv4-identity-resolvers-http>`.
    * - ``Environment``
      - The :ref:`environment variable resolver <sigv4-identity-resolvers-environment>`.

A client MAY support additional values. If it recognizes a value but cannot
support it, it MAY return an error that describes why. The client MUST return
an error in the following cases:

* The value is not a supported credential source.
* The credential source returns no credentials. For example, instance metadata
  returns an empty document.
* The credential source returns partial credentials. For example, only
  ``AWS_ACCESS_KEY_ID`` is set in the environment.


.. _aws-identity-resolvers-assume-role-source-profile:

Source profiles and role chaining
=================================

When a profile has ``source_profile``, the credentials in the named profile
MUST be fully resolved before they are used. If the source profile also assumes
a role, the client assumes that role first and uses the resulting credentials
to assume the role in the original profile.

.. code-block:: ini

    [profile A]
    role_arn = arn:aws:iam::987654321:role/RoleA
    source_profile = B

    [profile B]
    role_arn = arn:aws:iam::123456789:role/RoleB
    source_profile = C

    [profile C]
    aws_access_key_id = abc123
    aws_secret_access_key = def456

To create a client for profile ``A``, the client does the following:

#. Reads profile ``A``, which needs credentials from profile ``B``.
#. Reads profile ``B``, which needs credentials from profile ``C``.
#. Reads profile ``C`` and loads its static credentials.
#. Calls ``AssumeRole`` with the credentials from profile ``C`` and the role
   ARN of profile ``B``.
#. Calls ``AssumeRole`` with the credentials from step 4 and the role ARN of
   profile ``A``.
#. Uses the credentials from step 5 for the client.

Static credentials in the first profile are ignored when that profile has a
``source_profile``. In the following example the client assumes ``RoleA`` with
the credentials of profile ``B``, not those of profile ``A``.

.. code-block:: ini

    [profile A]
    aws_access_key_id = abc123
    aws_secret_access_key = def456
    role_arn = arn:aws:iam::123456789:role/RoleA
    source_profile = B

    [profile B]
    aws_access_key_id = ghi890
    aws_secret_access_key = jkl123

A profile used as a source profile can provide credentials through static
credentials, another role assumption, a web identity token, an
:ref:`IAM Identity Center (SSO) profile <aws-identity-resolvers-sso>`, or a
:ref:`login session <aws-identity-resolvers-login>`, among other resolvers. A
client that supports a profile with ``sso_session`` or the legacy SSO keys MUST
support that profile as a ``source_profile``. The order in which a client
considers the resolvers that apply to a single profile is defined in
:ref:`the default chain <aws-identity-resolvers-default-chain>`.

Static credentials end the chain
--------------------------------

A profile can contain both static credentials and role assumption
configuration. When a client follows a ``source_profile`` link and reaches a
profile that has static credentials, it MUST use those credentials and MUST NOT
resolve any role assumption configuration in that profile.

.. code-block:: ini

    [profile A]
    role_arn = arn:aws:iam::123456789:role/RoleA
    source_profile = B

    [profile B]
    aws_access_key_id = ghi890
    aws_secret_access_key = jkl123
    role_arn = arn:aws:iam::123456789:role/RoleB
    source_profile = C

    [profile C]
    aws_access_key_id = abc123
    aws_secret_access_key = def456

For a client created with profile ``A``, the client assumes ``RoleA`` with the
static credentials of profile ``B``. It does not assume ``RoleB`` and does not
read profile ``C``.

The same rule applies deeper in a chain. In the following configuration the
client reads profiles ``A``, ``B``, and ``C``. It assumes ``RoleB`` with the
static credentials of profile ``C``, then assumes ``RoleA`` with the result.
Profile ``D`` is never read.

.. code-block:: ini

    [profile A]
    role_arn = arn:aws:iam::123456789:role/RoleA
    source_profile = B

    [profile B]
    role_arn = arn:aws:iam::123456789:role/RoleB
    source_profile = C

    [profile C]
    aws_access_key_id = abc123
    aws_secret_access_key = def456
    role_arn = arn:aws:iam::123456789:role/RoleD
    source_profile = D

    [profile D]
    aws_access_key_id = abc123
    aws_secret_access_key = def456

Self-referencing profiles
-------------------------

A profile MAY name itself as its ``source_profile`` to use its own static
credentials as the source credentials.

.. code-block:: ini

    [profile A]
    aws_access_key_id = ghi890
    aws_secret_access_key = jkl123
    role_arn = arn:aws:iam::123456789:role/RoleA
    source_profile = A

In this case the client MUST use the static credentials in the profile to
assume the role. If a profile refers to itself and does not contain a complete
set of static credentials, the client MUST return an error.

Errors in the source profile
----------------------------

A client MUST return an error when:

* The profile named by ``source_profile`` does not exist.
* The source profile has partial static credentials. For example, it has
  ``aws_access_key_id`` but no ``aws_secret_access_key``, or the reverse.
* The chain of ``source_profile`` links contains a circular reference. A client
  MUST detect the cycle and MUST NOT follow it indefinitely. The cycle is an
  error even when the first profile in the chain has static credentials.

.. code-block:: ini

    [profile A]
    aws_access_key_id = abc123
    aws_secret_access_key = def456
    role_arn = arn:aws:iam::123456789:role/RoleA
    source_profile = B

    [profile B]
    role_arn = arn:aws:iam::123456789:role/RoleB
    source_profile = A

Resolving profile ``A`` fails when the client reads profile ``B``, because
profile ``B`` refers back to a profile that has already been visited.


.. _aws-identity-resolvers-assume-role-mfa:

Multi-factor authentication
===========================

If the profile sets ``mfa_serial``, the client MUST obtain a one-time token
code from the user for that device, for example by prompting. The client sends
the value of ``mfa_serial`` as ``SerialNumber`` and the code as ``TokenCode`` in
the ``AssumeRole`` call.

.. code-block:: ini

    [profile A]
    role_arn = arn:aws:iam::123456789:role/RoleA
    mfa_serial = arn:aws:iam::123456789012:mfa/user
    source_profile = B

    [profile B]
    aws_access_key_id = abc123
    aws_secret_access_key = def456


.. _aws-identity-resolvers-assume-role-call:

AssumeRole request
==================

The client calls ``AssumeRole`` on the AWS STS service with the following
members.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Member
      - Value
    * - ``RoleArn``
      - ``role_arn``
    * - ``RoleSessionName``
      - ``role_session_name``, when present.
    * - ``ExternalId``
      - ``external_id``, when present.
    * - ``SerialNumber``
      - ``mfa_serial``, when present.
    * - ``TokenCode``
      - The MFA token code obtained from the user, when ``mfa_serial`` is
        present.

The request is signed with the source credentials, which are the fully
resolved credentials of the source profile or the credentials returned by the
credential source.


Refreshing credentials
======================

Assumed role credentials are temporary. A client SHOULD refresh them as
described in :ref:`sigv4 credential refresh <sigv4-identity-resolvers-refresh>`.

In a chain of role assumptions, the credentials only need to be refreshed when
the top level credentials have expired (profile ``A`` in the examples above).
When refreshing, the client SHOULD refresh each profile in the same order in
which it first acquired them: the credentials of the deepest role assumption
first, and the credentials of the top level profile last.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `assume-role-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/assume-role-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/assume-role-tests.schema.json>`__:
  Assume role cases: source_profile and credential_source resolution, AssumeRole
  parameters, profile chaining, and invalid configurations. 26 tests.
