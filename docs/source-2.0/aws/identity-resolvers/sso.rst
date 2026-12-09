.. _aws-identity-resolvers-sso:

========================================
AWS IAM Identity Center (SSO) resolvers
========================================

Two resolvers use an AWS IAM Identity Center (SSO) access token that a user has
already obtained:

* The **SSO credential resolver** exchanges the access token for temporary AWS
  credentials with the SSO ``GetRoleCredentials`` operation. It is a sigv4
  identity resolver (see
  :ref:`sigv4 identity resolvers <sigv4-identity-resolvers>`).
* The **SSO token resolver** returns the access token as a bearer token for
  services that use bearer authentication (see
  :ref:`bearer token resolvers <bearer-token-resolvers>`).

The interactive login flows that create the access token, which use the
IAM Identity Center OIDC service (SSO-OIDC), are not specified in this
documentation. A separate tool, for example a command line interface, performs
the login and writes the session artifacts that the resolvers read. This page
specifies only how a client interacts with those artifacts: the profile
configuration that locates them, the cache directory and file names, the file
format, expiration and refresh, and file permissions.

A client MUST NOT start a login flow on its own when a cached token is missing,
expired, or invalid. Logging in requires user interaction, and a client that
resolves credentials in the middle of an operation cannot request it. The SSO
credential resolver MAY accept a callback that it invokes when the token enters
the expiration window. The SSO token resolver MUST NOT implement the login flow.


.. _aws-identity-resolvers-sso-config:

Profile configuration
=====================

Profiles that use IAM Identity Center are configured in the
:ref:`config files <aws-client-customizations-config-files>` in one of two formats.

SSO session format
------------------

A profile references an ``sso-session`` section by name. Several profiles can
reference the same section, so that they share one login.

.. code-block:: ini

    [profile sso-profile]
    sso_session = dev
    sso_account_id = 012345678901
    sso_role_name = SampleRole

    [sso-session dev]
    sso_region = us-east-1
    sso_start_url = https://d-abc123.awsapps.com/start

.. list-table::
    :header-rows: 1
    :widths: 22 18 60

    * - Key
      - Section
      - Description
    * - ``sso_session``
      - ``profile``
      - The name of an ``sso-session`` section.
    * - ``sso_account_id``
      - ``profile``
      - The AWS account ID to resolve credentials for. Required by the SSO
        credential resolver.
    * - ``sso_role_name``
      - ``profile``
      - The name of the IAM role in the account to resolve credentials for.
        Required by the SSO credential resolver.
    * - ``sso_region``
      - ``sso-session``
      - The AWS Region where the IAM Identity Center directory for
        ``sso_start_url`` is hosted. This is independent of the general
        ``region`` setting and MUST NOT be conflated with it.
    * - ``sso_start_url``
      - ``sso-session``
      - The start URL (also called the user portal URL) of the IAM Identity
        Center directory. The client uses the value exactly as configured. It
        MUST NOT resolve or rewrite it.

Both ``sso_region`` and ``sso_start_url`` MUST be set in the ``sso-session``
section. For a profile that has ``sso_session``, the client MUST return an error
when:

* The referenced ``sso-session`` section does not exist.
* The ``sso-session`` section does not have both ``sso_region`` and
  ``sso_start_url``.

The SSO token resolver MUST ignore ``sso_region`` and ``sso_start_url`` when
they are set on the profile instead of in an ``sso-session`` section. The SSO
credential resolver accepts these keys on the profile only to validate them. If
the profile and its ``sso-session`` section both set ``sso_region`` or
``sso_start_url`` and the values differ, the SSO credential resolver MUST return
a validation error.

A profile without ``sso_session`` is not resolved by the SSO token resolver. The
resolver MUST skip it without error so that later resolvers in the chain can run.

Legacy format
-------------

The legacy format does not reference an ``sso-session`` section. A client that
already supports it MUST continue to support it. New clients and new major
versions of a client SHOULD NOT support it (see
:ref:`the default chain <aws-identity-resolvers-default-chain>`). All four values
are set on the profile.

.. code-block:: ini

    [profile sample-profile]
    sso_account_id = 012345678901
    sso_region = us-east-1
    sso_role_name = SampleRole
    sso_start_url = https://d-abc123.awsapps.com/start

The meaning of each key is the same as in the SSO session format. If any of the
four values is missing, the SSO credential resolver MUST return an error that
the profile is invalid.

A profile is resolved by the SSO credential resolver when it sets
``sso_account_id`` or ``sso_role_name``. A profile that sets neither is ignored
by the SSO credential resolver, even if it sets ``sso_region`` or
``sso_start_url``.

.. code-block:: ini

    # Ignored by the SSO credential resolver: no sso_account_id or sso_role_name.
    [profile ignored-profile]
    sso_region = us-east-1
    sso_start_url = https://d-abc123.awsapps.com/start

    # Recognized but invalid: sso_role_name is missing.
    [profile missing-role-name]
    sso_account_id = 012345678901
    sso_region = us-east-1
    sso_start_url = https://d-abc123.awsapps.com/start


.. _aws-identity-resolvers-sso-artifacts:

Session artifacts
=================

The login tool stores the result of a login in the SSO cache directory,
``~/.aws/sso/cache/``. The directory can also contain client registration files
that the login tool uses for its own bookkeeping. The resolvers do not read or
write those files, and a client MUST NOT modify or delete any cache file other
than the token file that it is resolving.

Token file name
---------------

Each token is stored in a JSON file named after a SHA-1 hash:

* For a profile with ``sso_session``, the file name is the lowercase
  hexadecimal SHA-1 digest of the UTF-8 bytes of the ``sso-session`` **name**,
  followed by ``.json``. No other configuration value contributes to the name.
* For a legacy profile, the file name is the lowercase hexadecimal SHA-1 digest
  of the UTF-8 bytes of the ``sso_start_url`` value, followed by ``.json``. The
  value is the one configured in the profile, without URL resolution or
  normalization.

The hash is a way to produce a short, fixed length file name. It is not a
security mechanism.

.. code-block:: python

    # sso-session profile
    session_name_bytes = utf8_encode(session_name)
    cache_token_location = '~/.aws/sso/cache/' + sha1_hexdigest(session_name_bytes) + '.json'

    # legacy profile
    start_url_bytes = utf8_encode(start_url)
    cache_token_location = '~/.aws/sso/cache/' + sha1_hexdigest(start_url_bytes) + '.json'

.. list-table::
    :header-rows: 1
    :widths: 20 40 40

    * - Key type
      - Key
      - Token file
    * - ``sso-session`` name
      - ``admin``
      - ``~/.aws/sso/cache/d033e22ae348aeb5660fc2140aec35850c4da997.json``
    * - ``sso-session`` name
      - ``dev-scopes``
      - ``~/.aws/sso/cache/75e4d41276d8bd17f85986fc6cccef29fd725ce3.json``
    * - ``sso_start_url``
      - ``https://d-abc123.awsapps.com/start``
      - ``~/.aws/sso/cache/40a89917e3175433e361b710a9d43528d7f1890a.json``

Token file format
-----------------

The token file is a JSON document. It MAY be minified.

.. code-block:: json

    {
        "accessToken": "string",
        "expiresAt": "2019-11-14T04:05:45Z",
        "refreshToken": "string",
        "clientId": "ABCDEFG323242423121312312312312312",
        "clientSecret": "ABCDE123",
        "registrationExpiresAt": "2022-03-06T19:53:17Z",
        "region": "us-west-2",
        "startUrl": "https://d-abc123.awsapps.com/start"
    }

.. list-table::
    :header-rows: 1
    :widths: 25 15 60

    * - Field
      - Required
      - Description
    * - ``accessToken``
      - Yes
      - An opaque string returned by SSO-OIDC. A client MUST treat it as an
        opaque UTF-8 string. It MUST NOT decode, introspect, or validate it.
    * - ``expiresAt``
      - Yes
      - The expiration time of ``accessToken`` as an
        `RFC 3339 <https://datatracker.ietf.org/doc/html/rfc3339>`_ timestamp.
    * - ``refreshToken``
      - No
      - An opaque string returned by SSO-OIDC that is used to obtain a new
        ``accessToken``. A client MUST treat it as an opaque UTF-8 string.
    * - ``clientId``
      - No
      - The client ID of the SSO-OIDC client registration that the login tool
        created. Used with ``refreshToken`` and ``clientSecret`` to refresh the
        token.
    * - ``clientSecret``
      - No
      - The client secret of the registration. Used with ``refreshToken`` and
        ``clientId`` to refresh the token.
    * - ``registrationExpiresAt``
      - No
      - The expiration time of the client registration (``clientId`` and
        ``clientSecret``) as an RFC 3339 timestamp.
    * - ``region``
      - No
      - The ``sso_region`` the login tool used. It is informational. Logic that
        needs the SSO Region MUST use ``sso_region`` from the configuration and
        MUST NOT use this field.
    * - ``startUrl``
      - No
      - The ``sso_start_url`` the login tool used. It is informational. Logic
        that needs the start URL MUST use ``sso_start_url`` from the
        configuration and MUST NOT use this field.

A legacy profile uses the same file format. A client that reads a token for a
legacy profile needs only ``accessToken`` and ``expiresAt``.

If a loaded token is missing a required field, the client MUST return an error
that the cached token is invalid. If a loaded token has expired and does not
have enough metadata to refresh it, the client MUST return an error that the
token has expired and cannot be refreshed.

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


.. _aws-identity-resolvers-sso-token:

SSO token resolver
==================

The SSO token resolver loads the cached token for the ``sso-session`` that a
profile references, refreshes it when needed, and returns it as a bearer token.
The resolver is specific to AWS, so a client SHOULD implement it in the AWS
specific part of client generation, not in the generic bearer token support.

The resolver returns a token whose value is ``accessToken`` and whose
expiration is ``expiresAt``. It is the first resolver in the default bearer
token resolver chain (see
:ref:`bearer token identities <bearer-token-resolvers-tokens>`).

Refresh
-------

The SSO token resolver MUST NOT return an expired token. A client MUST attempt
to refresh an expired token, and SHOULD define a refresh window so that it
begins refreshing at least 5 minutes before ``expiresAt``.

To refresh a token, the resolver MUST do the following:

#. Reload the token from disk, in case another process has already refreshed it.
#. If the reloaded token is still in the refresh window and has ``clientId``,
   ``clientSecret``, and ``refreshToken``, call the SSO-OIDC ``CreateToken``
   operation. If any of the three is missing, the resolver MUST NOT call
   ``CreateToken``. If ``registrationExpiresAt`` is present and has passed, the
   registration is no longer valid and the resolver MUST NOT call
   ``CreateToken``.
#. On success, write the updated token to the cache file.

The ``CreateToken`` request has the following members.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Member
      - Value
    * - ``clientId``
      - The ``clientId`` from the token file.
    * - ``clientSecret``
      - The ``clientSecret`` from the token file.
    * - ``refreshToken``
      - The ``refreshToken`` from the token file.
    * - ``grantType``
      - ``refresh_token``

The client for ``CreateToken`` SHOULD use the default retry configuration of the
service and client, and MUST use the Region configured in ``sso_region``. If
the request fails after the standard retries, the resolver MUST NOT retry it
further in the same refresh attempt.

When ``CreateToken`` succeeds, the resolver writes the token file in the format
above. It sets ``accessToken`` and ``refreshToken`` from the response, and sets
``expiresAt`` to the time of the response plus ``expiresIn`` seconds. If the
response has no ``refreshToken``, the written file MUST NOT contain the old
``refreshToken``. The resolver preserves the other fields of the file.

If a refresh fails for any reason, the resolver MUST continue to use the
existing token until it expires, and MUST continue to attempt refreshes while
the token is in the refresh window. It MUST NOT attempt to refresh more than
once every 30 seconds. If the token has passed its expiration time and cannot be
refreshed, the resolver MUST return an error that the token has expired.

A client that supports asynchronous refresh SHOULD implement a more elaborate
refresh and retry strategy so that refreshing does not block operation calls.
For example, it can refresh the token in the background.

The following pseudocode shows the refresh logic in a simplified synchronous
form. The call to this function MUST be debounced to run at most once every 30
seconds.

.. code-block:: python

    def attempt_refresh(token_json):
        if not needs_refresh(token_json):
            # The token has plenty of time left.
            return token_json

        # The token is in the refresh window. Reload it from disk first.
        try:
            token_json = load_cached_token(sso_session_name)
        except FileSystemError:
            # If the file cannot be loaded, continue with the current token.
            return token_json

        if not needs_refresh(token_json):
            return token_json

        if can_refresh_token(token_json):
            try:
                response = client.create_token(
                    grantType='refresh_token',
                    clientId=token_json['clientId'],
                    clientSecret=token_json['clientSecret'],
                    refreshToken=token_json['refreshToken'],
                )
                token_json = convert_token_response(response)
                cache_token_to_disk(token_json)
                return token_json
            except FileSystemError:
                # The cache write failed. Use the token the service returned.
                return token_json
            except ServiceError:
                # Fall through to the hard expiration check.
                pass

        if is_expired(token_json):
            raise Exception("Token is expired and failed to refresh")

        # The token was not refreshed. Keep using it until it expires.
        return token_json

Token cases
-----------

The following cases show how the resolver treats a cached token, assuming a
valid profile and a current time of ``2021-12-25T13:30:00Z``.

.. list-table::
    :header-rows: 1
    :widths: 45 55

    * - Cached token
      - Result
    * - All fields present, ``expiresAt`` of ``2021-12-25T21:30:00Z``.
      - The token is returned without a refresh request.
    * - Only ``accessToken`` and ``expiresAt`` (``2021-12-25T21:30:00Z``).
      - The token is returned without a refresh request.
    * - Only ``accessToken`` and ``expiresAt`` (``2021-12-25T13:00:00Z``).
      - Error: the token has expired and cannot be refreshed.
    * - ``accessToken`` is missing, or ``expiresAt`` is missing.
      - Error: the cached token is invalid.
    * - Expired ``expiresAt``, with ``clientId``, ``clientSecret``,
        ``refreshToken``, and a valid ``registrationExpiresAt``. ``CreateToken``
        returns ``accessToken``, ``expiresIn`` of ``28800``, and a new
        ``refreshToken``.
      - The new token is returned with ``expiresAt`` of
        ``2021-12-25T21:30:00Z`` and is written to the file with the new
        ``accessToken``, ``expiresAt``, and ``refreshToken``. Other fields are
        unchanged.
    * - As the previous case, but ``CreateToken`` does not return a
        ``refreshToken``.
      - The token is returned and written to the file without a
        ``refreshToken``.
    * - Expired ``expiresAt`` and a ``registrationExpiresAt`` in the past.
      - Error: the token has expired. No ``CreateToken`` request is made.

For profile resolution, a profile with a valid ``sso_session`` resolves a token.
A profile without ``sso_session`` is skipped without error. A profile whose
``sso-session`` section lacks ``sso_region`` or ``sso_start_url``, or names a
section that does not exist, results in an error.


.. _aws-identity-resolvers-sso-credentials:

SSO credential resolver
=======================

The SSO credential resolver is a profile based resolver. It obtains an access
token, then exchanges it for AWS credentials for the account and role named in
the profile.

Acquiring a token
-----------------

* If the profile has ``sso_session``, the resolver MUST use the
  :ref:`SSO token resolver <aws-identity-resolvers-sso-token>` to obtain the
  token. It MUST obtain the token from the token resolver each time it calls
  ``GetRoleCredentials`` to acquire or refresh credentials. This provides the
  refresh behavior of the token resolver.
* If the profile does not have ``sso_session`` and is a valid legacy profile,
  the resolver MUST read the token from the cache as described in
  :ref:`aws-identity-resolvers-sso-legacy-token`.

The resolver MUST NOT cache the token in memory. Every attempt to resolve
credentials MUST reload the token, so that it always uses the latest one.

.. _aws-identity-resolvers-sso-legacy-token:

Legacy token acquisition
------------------------

For a legacy profile, the resolver reads the token file named by the hash of
``sso_start_url``. If the file does not exist or has an invalid format, the
resolver MUST return an error that states that the cached token is invalid and
that the login flow must be run to create a new token. If the client implements
a login flow, the error SHOULD include guidance on how to run it. Otherwise, the
following message MAY be used when the login tool is the AWS CLI:

.. code-block:: text

    The SSO session associated with this profile has expired or is
    otherwise invalid. To refresh this SSO session run aws sso login
    with the corresponding profile.

The resolver MUST use the cached token until its ``expiresAt`` time. A token
that is not yet expired can still have been invalidated by the service, so a
later ``GetRoleCredentials`` call can fail. The legacy flow does not refresh the
token.

Exchanging the token for credentials
------------------------------------

The resolver calls the ``GetRoleCredentials`` operation of the SSO service. The
SSO client MUST use the Region configured in ``sso_region``. The client MAY use
anonymous credentials or be configured not to sign requests, but it SHOULD NOT
require that configuration in order to work.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Member
      - Value
    * - ``AccountId``
      - ``sso_account_id``
    * - ``RoleName``
      - ``sso_role_name``
    * - ``AccessToken``
      - The access token acquired above.

A successful response contains the following credentials.

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Member
      - Description
    * - ``AccessKeyId``
      - The access key ID of the temporary credentials.
    * - ``SecretAccessKey``
      - The secret access key of the temporary credentials.
    * - ``SessionToken``
      - The session token of the temporary credentials.
    * - ``Expiration``
      - The expiration time of the credentials as a ``long`` in epoch
        milliseconds. This is not modeled as a timestamp, so the client
        converts it to a timestamp itself.

A client SHOULD cache the resulting credentials. When they must be refreshed,
the resolver repeats token acquisition and the ``GetRoleCredentials`` call. See
:ref:`sigv4 credential refresh <sigv4-identity-resolvers-refresh>`.

The following pseudocode summarizes the resolver.

.. code-block:: python

    def sso_credentials(profile):
        if not valid_sso_profile(profile):
            # Raise if the profile is invalid, or return None if the profile
            # is not an SSO profile so that the next resolver runs.
            return None

        if profile.sso_session is not None:
            token = SSOTokenResolver(profile).token
        else:
            token = load_cached_token(sha1_hexdigest(profile.sso_start_url))
            if is_expired(token):
                raise ExpiredTokenException(token)

        sso_client = create_sso_client(region=profile.sso_region)
        response = sso_client.get_role_credentials(
            AccountId=profile.sso_account_id,
            RoleName=profile.sso_role_name,
            AccessToken=token['accessToken'],
        )
        return format_sso_credentials(response)

Chain integration
-----------------

If a client adds the SSO credential resolver to its default chain, the resolver
follows the web identity resolver for profiles and precedes the login session
and process resolvers. See
:ref:`the default chain <aws-identity-resolvers-default-chain>`.

If a client supports the SSO credential resolver, it MUST support a profile that
uses the resolver as the ``source_profile`` of an
:ref:`assume role <aws-identity-resolvers-assume-role>` profile.

Test cases
==========

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `sso-token-cache-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/sso-token-cache-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/sso-token-cache-tests.schema.json>`__:
  SSO token provider cases for cached token validation, expiry and refresh. 8
  tests.
* `sso-token-location-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/sso-token-location-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/sso-token-location-tests.schema.json>`__:
  SSO cached token file name cases, derived from the SHA1 hash of the
  sso-session name. 2 tests.
* `sso-token-profile-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/sso-token-profile-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/identity-resolvers/tests/sso-token-profile-tests.schema.json>`__:
  SSO token provider cases for shared config profiles and sso-session sections.
  6 tests.
