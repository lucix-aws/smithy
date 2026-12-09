.. _aws-identity-resolvers-login:

==================================
AWS Sign-In login session resolver
==================================

The login session resolver provides AWS credentials that correspond to a
session created with AWS Sign-In, for example the session that a user starts
in the AWS Management Console. The credentials are temporary and are refreshed
with the AWS Sign-In ``CreateOAuth2Token`` operation. It is a sigv4 identity
resolver (see :ref:`sigv4 identity resolvers <sigv4-identity-resolvers>`).

The interactive login flow that creates the session, which uses AWS Sign-In and
a browser, is not specified in this documentation. A separate tool, for example
a command line interface, performs the login, writes the session artifacts, and
adds ``login_session`` to a profile. This page specifies only how a client
interacts with those artifacts: the profile configuration that locates them, the
cache directory and file names, the file format, expiration and refresh, and
file permissions.

A client MUST NOT start a login flow on its own. If the session is missing or
cannot be refreshed, the client returns an error that tells the user to log in
again.


.. _aws-identity-resolvers-login-config:

Profile configuration
=====================

A profile uses the resolver when it sets ``login_session``. The value is the
ARN of the identity that the user signed in as, and the login tool writes it to
the profile. A client treats the value as an opaque string that identifies the
session.

.. code-block:: ini

    [profile dev]
    login_session = arn:aws:iam::0123456789012:user/Admin

If ``login_session`` is not present in the resolved profile, the client MUST
continue to search its credential chain.

A client MUST support the login session resolver as part of its default
credential chain. In the chain, the resolver follows the profile based SSO
resolvers and precedes the process credentials resolver. See
:ref:`the default chain <aws-identity-resolvers-default-chain>`.


.. _aws-identity-resolvers-login-artifacts:

Session artifacts
=================

Cache directory and file name
-----------------------------

The login tool stores each session in a JSON file in the login cache directory.
The default directory is ``~/.aws/login/cache`` on Linux and macOS, and
``%USERPROFILE%\.aws\login\cache`` on Windows. A client MUST support the
``AWS_LOGIN_CACHE_DIRECTORY`` environment variable, which replaces the default
directory.

The file name is the lowercase hexadecimal SHA-256 digest of the UTF-8 bytes of
the ``login_session`` value, followed by ``.json``. The client MUST remove
leading and trailing whitespace from the value before it computes the hash.

.. code-block:: python

    directory = os.environ.get('AWS_LOGIN_CACHE_DIRECTORY', '~/.aws/login/cache')
    login_session_bytes = utf8_encode(login_session.strip())
    login_session_sha256 = sha256_hexdigest(login_session_bytes)
    cache_token_location = directory + os.path.sep + login_session_sha256 + '.json'

For example, the ``login_session`` value
``arn:aws:sts::012345678910:assumed-role/Admin/admin`` is stored in the file
``4b0ba8f99f075c0633e122fd73346ce203a3faf18ea0310eb2d29df1bab2e255.json``.

If the token file does not exist, the client MUST return an error and SHOULD
tell the user that they need to log in again. The error SHOULD use the idiomatic
error type of the client. For example, a command line tool can print:

.. code-block:: text

    Failed to load cached credentials for profile 'login', please reauthenticate.

Token file format
-----------------

The token file is a JSON document. It MAY be minified.

.. code-block:: json

    {
      "accessToken": {
        "accessKeyId": "AKIAIOSFODNN7EXAMPLE",
        "secretAccessKey": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
        "sessionToken": "AQoEXAMPLEH4aoAH0gNCAPyJxz4BlCFFxWNE1OPTgk5TthT+FvwqnKwRcOIfrRh3c/LTo6UDdyJwOOvEVPvLXCrrrUtdnniCEXAMPLE",
        "accountId": "012345678901",
        "expiresAt": "2025-09-14T04:05:45Z"
      },
      "tokenType": "aws_sigv4",
      "refreshToken": "<opaque string>",
      "idToken": "<JWT>",
      "clientId": "arn:aws:signin:::devtools/same-device",
      "dpopKey": "-----BEGIN EC PRIVATE KEY-----\n...\n-----END EC PRIVATE KEY-----\n"
    }

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Field
      - Description
    * - ``accessToken``
      - An object that contains the temporary credentials and their metadata.
    * - ``accessToken.accessKeyId``, ``accessToken.secretAccessKey``, ``accessToken.sessionToken``
      - The temporary credentials returned by AWS Sign-In.
    * - ``accessToken.accountId``
      - The 12-digit AWS account ID, stored as a string. AWS Sign-In does not
        return it. The login tool derives it from the ``login_session`` ARN, as
        the fifth component when the ARN is split on ``:``.
    * - ``accessToken.expiresAt``
      - The expiration time of the credentials as an
        `RFC 3339 <https://datatracker.ietf.org/doc/html/rfc3339>`_ timestamp.
    * - ``tokenType``
      - The token type returned by AWS Sign-In. The only value currently
        expected is ``aws_sigv4``.
    * - ``refreshToken``
      - An opaque string returned by AWS Sign-In.
    * - ``idToken``
      - A JSON Web Token that contains information from AWS Sign-In about the
        account and role or user that the credentials are for.
    * - ``clientId``
      - The ARN of the client ID that was used to acquire the token, either
        ``arn:aws:signin:::devtools/same-device`` or
        ``arn:aws:signin:::devtools/cross-device``.
    * - ``dpopKey``
      - The contents of a PEM file that holds the private key used to sign DPoP
        proofs. The key is the base64 encoding of the ``ECPrivateKey`` structure
        defined in
        `RFC 5915 <https://datatracker.ietf.org/doc/html/rfc5915>`_ and
        includes the public key coordinates, because some languages cannot
        derive them without additional dependencies.

File permissions
----------------

On UNIX platforms (Linux and macOS), when a client creates a cache file or the
cache directory, the following rules apply:

* The permissions of a new cache file MUST be ``0600``.
* The permissions of a new cache directory MUST be ``0700``. (Directories need
  the execute bit.)
* A client MUST set permissions only on a file or directory that it creates. It
  MUST NOT change the permissions of an existing file or directory, because the
  user may have set them to any value.
* Setting permissions MUST be atomic with creating the file or directory. If
  setting permissions fails, the client MUST return an error and not continue.
  On targets that cannot set permissions in the call that creates the file, the
  client SHOULD make a best-effort attempt to delete the file or directory it
  created.
* On platforms that are not UNIX, a client MUST NOT attempt to set permissions.

A client SHOULD offer an opt-out. The environment variable
``AWS_RESTRICT_FILE_PERMISSIONS`` takes one of the following values, which are
case-insensitive.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Value
      - Behavior
    * - ``USER_READ_WRITE``
      - The default. Newly created cache files get owner read and write
        permissions only (``0600``), and newly created directories get owner
        only permissions (``0700``). Existing files and directories are not
        modified.
    * - ``UNRESTRICTED``
      - The client does not set permissions and relies on the default umask of
        the system.


Resolving credentials
=====================

When it loads the token file, the client MUST validate that the following are
present: ``accessToken`` with its keys, ``clientId``, ``refreshToken``, and
``dpopKey``. If any of them is missing, the client MUST return an error. If the
client depends on an AWS Sign-In service client to refresh the token and that
client is not available, the error SHOULD tell the user how to add it.

If the credentials are valid according to ``accessToken.expiresAt``, the
resolver returns ``accessKeyId``, ``secretAccessKey``, ``sessionToken``, and
``accountId`` as AWS credentials, in whatever form the client represents
temporary credentials, with the expiration set to ``expiresAt``. The credentials
are compatible with the sigv4 and sigv4a signers.

If the credentials have expired, the client refreshes them as described below.


.. _aws-identity-resolvers-login-refresh:

Refreshing the session
======================

The resolver MUST NOT return expired credentials. A client MUST attempt to
refresh them when they have expired.

To refresh, the resolver MUST first reload the token file from disk, because
another process can have refreshed the token already. If it still needs to
refresh, it MUST call the AWS Sign-In ``CreateOAuth2Token`` operation with a
``tokenInput`` structure that contains the following members.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Member
      - Value
    * - ``clientId``
      - The ``clientId`` from the token file.
    * - ``grantType``
      - ``refresh_token``
    * - ``refreshToken``
      - The ``refreshToken`` from the token file.

``CreateOAuth2Token`` is an unauthenticated operation. The client MUST use its
existing Region resolution logic to determine the Region for the request. The
request carries a DPoP proof, which is described in
:ref:`aws-identity-resolvers-login-dpop`.

To avoid blocking operation calls:

* A client SHOULD define a refresh window and attempt to refresh before the
  credentials expire.
* A client SHOULD refresh without blocking the threads of the application. For
  example, it can refresh eagerly in the background. A client that refreshes
  asynchronously MUST ensure that only one refresh attempt is in progress at a
  time.

If a refresh does not produce new credentials for any reason, the client MUST
continue to use the existing credentials until they expire. The client MUST log
each failed refresh attempt.

Errors
------

When ``CreateOAuth2Token`` returns the ``AccessDeniedException`` error with one
of the following values in its ``error`` member, the client MUST raise a client
error that tells the user to authenticate again. For any other error from
``CreateOAuth2Token``, the client MUST raise the service error.

.. list-table::
    :header-rows: 1
    :widths: 28 32 40

    * - ``error`` value
      - Meaning
      - Suggested message
    * - ``TOKEN_EXPIRED``
      - The refresh token has expired.
      - Your session has expired. Please reauthenticate.
    * - ``USER_CREDENTIALS_CHANGED``
      - The user changed their password, which invalidates existing refresh
        tokens.
      - Unable to refresh credentials because of a change in your password.
        Please reauthenticate with your new password.
    * - ``INSUFFICIENT_PERMISSIONS``
      - The user no longer has the ``signin:CreateOAuth2Token`` permission.
      - Unable to refresh credentials due to insufficient permissions. You may
        be missing permission for the 'signin:CreateOAuth2Token' action.

If the client or its tool provides a login command, the message SHOULD name it.

Writing the refreshed token
---------------------------

After a successful refresh, the client MUST write the updated token to the
cache file in the format described above. It updates the following fields from
the response and preserves all other fields of the original token:

* ``accessToken.accessKeyId``, ``accessToken.secretAccessKey``, and
  ``accessToken.sessionToken``.
* ``accessToken.expiresAt``. ``CreateOAuth2Token`` returns ``expiresIn`` as a
  number of seconds, outside of ``accessToken``. The client MUST convert it to an
  RFC 3339 timestamp from the current time, as close as possible to the moment
  it received the response, and store it inside the ``accessToken`` object.
* ``refreshToken``.


.. _aws-identity-resolvers-login-dpop:

Demonstrating proof of possession
=================================

A client MUST support
`RFC 9449 <https://datatracker.ietf.org/doc/html/rfc9449>`_ (OAuth 2.0
Demonstrating Proof of Possession, DPoP). The client MUST sign each refresh
request with the private key in ``dpopKey``, which is the key that was used when
the access token and refresh token were first obtained. This lets the service
verify that a refresh request comes from the client that originally requested
the token, so that an intercepted refresh token cannot be used by another party.

The client MUST set the ``DPoP`` HTTP header of each ``CreateOAuth2Token``
request to a signed JSON Web Token
(`RFC 7519 <https://datatracker.ietf.org/doc/html/rfc7519>`_) that includes a
JSON Web Key (`RFC 7517 <https://datatracker.ietf.org/doc/html/rfc7517>`_). The
signature algorithm MUST be ES256 (ECDSA using P-256 and SHA-256). If the
language, standard library, or existing dependencies of a client do not support
ES256, the client SHOULD implement it with a library such as the AWS Common
Runtime.

To generate the header value, the client MUST:

#. Load the private key from ``dpopKey`` in the token file.
#. Build the JWT header and payload described below. They are JSON objects. The
   client does not need to canonicalize them or remove white space.
#. Encode the header and the payload with base64url
   (`RFC 4648 section 5 <https://www.rfc-editor.org/rfc/rfc4648#section-5>`_,
   without padding) and join them with a period.
#. Sign the result of step 3 with the key from step 1.
#. Encode the signature with base64url and append it after another period.
#. Set the ``DPoP`` header to the result of step 5.

The header contains the following members.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Member
      - Value
    * - ``typ``
      - ``dpop+jwt``
    * - ``alg``
      - ``ES256``
    * - ``jwk``
      - An object with ``kty`` set to ``EC``, ``crv`` set to ``P-256``, and
        ``x`` and ``y`` set to the base64url encoding of the public key
        coordinates. Each coordinate is an unsigned big-endian integer of 32
        bytes.

The payload contains the following members.

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Member
      - Value
    * - ``jti``
      - A unique identifier, such as a random version 4 UUID.
    * - ``htm``
      - ``POST``
    * - ``htu``
      - The URL that the ``CreateOAuth2Token`` request is sent to, including the
        path.
    * - ``iat``
      - The current UTC time as the number of seconds since
        ``1970-01-01T00:00:00Z``.

An ECDSA P-256 signature is a pair of unsigned integers ``(R, S)``. A JSON Web
Signature requires the signature to be the 32-byte representation of ``R``
followed by the 32-byte representation of ``S``, which is 64 bytes in total,
before it is base64url encoded. If a signer returns another format, such as
ASN.1, the client MUST extract ``R`` and ``S`` and convert them.

.. code-block:: python

    private_key = serialization.load_pem_private_key(token_json['dpopKey'])
    public_numbers = private_key.public_key().public_numbers()

    header = {
        "typ": "dpop+jwt",
        "alg": "ES256",
        "jwk": {
            "kty": "EC",
            "x": base64url_encode(public_numbers.x.to_bytes(32, 'big')),
            "y": base64url_encode(public_numbers.y.to_bytes(32, 'big')),
            "crv": "P-256",
        },
    }
    payload = {
        "jti": str(uuid.uuid4()),
        "htm": "POST",
        "htu": request_url,  # the full URL of the CreateOAuth2Token request
        "iat": int(time.time()),
    }

    message = base64url_encode(json.dumps(header)) + '.' + base64url_encode(json.dumps(payload))
    signature = private_key.sign(message, ec.ECDSA(hashes.SHA256()))
    r, s = decode_dss_signature(signature)
    signature_bytes = r.to_bytes(32, 'big') + s.to_bytes(32, 'big')
    header_value = message + '.' + base64url_encode(signature_bytes)

Because ``htu`` is the URL the request is sent to, a client SHOULD compute the
proof after endpoint resolution. A client that models authentication with
identity resolvers and signers SHOULD implement DPoP as an authentication scheme
whose identity resolver provides the private key and whose signer calculates and
sets the header. Other clients MAY use an interceptor that runs after endpoint
resolution. A client that must compute the proof while it builds the request
SHOULD use the same endpoint resolution as the actual request, either by calling
its endpoint resolver directly or by simulating a request.

After it decides to refresh, a client SHOULD NOT read the token file again to
get ``dpopKey``, because another process can have updated the file between that
decision and the calculation of the proof.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `login-provider-test-cases.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/login-provider-test-cases.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/login-provider-test-cases.schema.json>`__:
  Login session credentials provider cases. 13 tests.
