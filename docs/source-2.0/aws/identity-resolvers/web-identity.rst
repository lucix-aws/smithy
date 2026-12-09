.. _aws-identity-resolvers-web-identity:

====================================
Assume role with web identity tokens
====================================

The web identity resolver obtains temporary AWS credentials by exchanging an
OpenID Connect (OIDC) token for credentials with the AWS Security Token Service
(STS) ``AssumeRoleWithWebIdentity`` operation. It is useful in environments
where an external system issues OIDC tokens to workloads, for example a
Kubernetes cluster that projects a service account token into each container.

This is a sigv4 identity resolver (see
:ref:`sigv4 identity resolvers <sigv4-identity-resolvers>`).


Configuration
=============

The resolver takes two required values and one optional value.

.. list-table::
    :header-rows: 1
    :widths: 30 25 12 33

    * - Environment variable
      - Config file key
      - Required
      - Description
    * - ``AWS_WEB_IDENTITY_TOKEN_FILE``
      - ``web_identity_token_file``
      - Yes
      - Path to the file that contains the OIDC token.
    * - ``AWS_ROLE_ARN``
      - ``role_arn``
      - Yes
      - The ARN of the IAM role to assume.
    * - ``AWS_ROLE_SESSION_NAME``
      - ``role_session_name``
      - No
      - A name that identifies the session.

A client MUST first attempt to read these values from environment variables.
If at least one of the required values is not defined in the environment, the
client MUST then attempt to read them from the profile that is currently active
in the :ref:`config files <aws-client-customizations-config-files>`.

.. code-block:: ini

    [profile web-identity]
    web_identity_token_file = /var/run/secrets/token
    role_arn = arn:aws:iam::123456789012:role/MyRole
    role_session_name = my-session

.. code-block:: text

    AWS_WEB_IDENTITY_TOKEN_FILE=/var/run/secrets/token
    AWS_ROLE_ARN=arn:aws:iam::123456789012:role/MyRole
    AWS_ROLE_SESSION_NAME=my-session

If the environment and the profile both define the settings, the environment
values win. With ``AWS_ROLE_ARN=some-arn-1`` in the environment and
``role_arn = some-arn-2`` in the active profile, the client assumes
``some-arn-1`` and reads the token from the file named by
``AWS_WEB_IDENTITY_TOKEN_FILE``.

If the path in ``AWS_WEB_IDENTITY_TOKEN_FILE`` or ``web_identity_token_file``
is not absolute, the client MUST resolve it relative to the working directory
of the process.


Assuming the role
=================

To obtain credentials the client performs two steps:

#. Loads the OIDC token from the file.
#. Calls ``AssumeRoleWithWebIdentity`` with the resolved values and the token.

.. code-block:: json

    {
        "RoleArn": "<role_arn>",
        "WebIdentityToken": "<contents of the token file>",
        "RoleSessionName": "<role_session_name>"
    }

The client MUST load the current contents of the token file before each call
to STS. A client MUST NOT use credentials that have expired to sign a request.
To reduce STS calls and disk reads, a client MAY cache the result of
``AssumeRoleWithWebIdentity`` and repeat both steps only when the credentials
are near their expiration time (see
:ref:`sigv4 credential refresh <sigv4-identity-resolvers-refresh>`).

In the default credential chain, the web identity resolver MUST be placed
before the AWS EC2 instance metadata resolver, so that it can supply
credentials before the chain falls back to instance credentials. See
:ref:`the default chain <aws-identity-resolvers-default-chain>`.


Loading the token
=================

A client assumes that an external process, such as Kubernetes, creates the
token file and refreshes it at regular intervals. How the token is generated is
outside the scope of the resolver.

* The file contains the encoded OIDC token, which is a JSON Web Token (three
  base64-encoded strings joined by ``.``). The client MUST read it as an ASCII
  string.
* The file is complete whenever it exists. A client MAY assume that updates to
  the file are atomic and does not need to handle partially written files.
* To load the token, the client opens the file, reads its entire contents, and
  decodes them. The token is complete when the client reaches end of file.

A client MAY optimize loading. For example, if it can reliably determine that
the file has not changed since the last read, it MAY reuse the previously read
value, or it MAY use a file system watcher to learn when the file changes.


Session name
============

If ``AWS_ROLE_SESSION_NAME`` and ``role_session_name`` are both unset, the
client MUST generate a session name. The generated name MUST be the same for
the lifetime of the process, and every instance of the web identity resolver in
the same process MUST use the same generated name.

The name MUST satisfy the ``RoleSessionName`` constraints of STS:

* Its length is between 2 and 64 characters, inclusive.
* It matches the regular expression ``[\w+=,.@-]*``.

A random UUID in its string form is a suitable name.


Errors and retries
==================

Either step can fail. The client MUST treat some failures as retryable and
repeat the process. The exact retry strategy is up to the client. One possible
strategy is to retry at most 3 times, for at most 4 attempts, with exponential
backoff between attempts.

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Failure
      - Behavior
    * - Any error while loading the token file
      - Retryable.
    * - STS ``ExpiredToken`` (HTTP status 400)
      - Retryable. The OIDC token has expired, so the client MUST perform both
        steps again, which loads the token file again.
    * - STS ``IDPCommunicationError`` (HTTP status 400)
      - Retryable. STS could not communicate with the identity provider that
        issued the token. The client SHOULD repeat only the call to
        ``AssumeRoleWithWebIdentity``.
    * - Any other error from STS
      - Not retryable.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `web-identity-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/web-identity-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/web-identity-tests.schema.json>`__:
  Web identity credentials provider cases: configuration sources and precedence,
  retry behavior, and session name generation. 7 tests.
