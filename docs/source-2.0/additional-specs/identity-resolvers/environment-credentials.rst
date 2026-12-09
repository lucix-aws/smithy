.. _sigv4-identity-resolvers-environment:

=======================
Environment credentials
=======================

The environment credentials resolver builds credentials from environment
variables of the client process. It reads static credentials, so they do not
expire and are not refreshed.

Variables
=========

.. list-table::
    :header-rows: 1
    :widths: 30 12 58

    * - Name
      - Required
      - Description
    * - ``{PREFIX}_ACCESS_KEY_ID``
      - Yes
      - The access key ID of the credentials.
    * - ``{PREFIX}_SECRET_ACCESS_KEY``
      - Yes
      - The secret access key of the credentials.
    * - ``{PREFIX}_SESSION_TOKEN``
      - No
      - The session token of the credentials. Temporary credentials returned by
        a token service carry a session token.
    * - ``{PREFIX}_ACCOUNT_ID``
      - No
      - The ID of the account that the credentials belong to. Clients use it for
        account ID based endpoint routing.

Resolution
==========

When resolving credentials, the client **MUST** check that all required
variables are set. If any is missing, the resolver **MUST** fail to resolve,
which lets a :ref:`resolver chain <sigv4-identity-resolvers-chain>` continue
with the next resolver.

If all required variables are set, the resolver **MUST** return credentials with
the values from the environment. The resolver **MUST** include the values of the
optional variables that are set in the returned credentials.

.. code-block:: text

    {PREFIX}_ACCESS_KEY_ID=example-access-key-id
    {PREFIX}_SECRET_ACCESS_KEY=example-secret-access-key
    {PREFIX}_SESSION_TOKEN=example-session-token

Expiration variable
===================

Clients **MUST NOT** implement an environment variable that carries an
expiration time for the credentials, such as ``{PREFIX}_CREDENTIAL_EXPIRATION``.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `env-credentials-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/env-credentials-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/env-credentials-tests.schema.json>`__:
  Environment credentials provider cases: required and optional variables, and
  failure when a required variable is missing. 6 tests.
