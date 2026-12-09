.. _sigv4-identity-resolvers-http:

================
HTTP credentials
================

The HTTP credentials resolver retrieves credentials from an HTTP(S) endpoint
that the environment names. It generalizes the container credentials resolver
used on container services, so that any environment can vend credentials to a
client without a service-specific resolver. The resolver sends plain HTTP
requests only to loopback addresses and to a fixed set of link-local container
hosts. An endpoint outside those addresses must use HTTPS. The request can carry
an authorization token that the environment supplies.

The resolver **MUST** send the credentials request with the HTTP ``GET`` method.

Request URI
===========

The resolver **MUST** read the following variables, in order of priority, to
determine the request URI:

#. ``{PREFIX}_CONTAINER_CREDENTIALS_RELATIVE_URI``. The resolver appends its
   value to the container credentials host ``http://169.254.170.2``.
#. ``{PREFIX}_CONTAINER_CREDENTIALS_FULL_URI``. The resolver uses its value
   as is.

If neither variable yields a value, the resolver **MUST** fail to resolve and
report that no endpoint is configured. The resolver **MAY** check that the
resulting URI is syntactically valid (for example against :rfc:`3986`) and fail
to resolve if it is not.

URI validation
--------------

Resolvers **SHOULD** support DNS lookup for URIs that give the host as a
hostname. A resolver that does not support DNS lookup **MUST** fail to resolve
if the URI host is not an IP address and the URI scheme is not HTTPS.

If the scheme of the URI is HTTPS, the resolver can use any host name in the
request. Otherwise, the resolver **MUST** fail to resolve unless the host
satisfies at least one of the following conditions:

* The host is in a loopback range: IPv4 ``127.0.0.0/8`` or IPv6 ``::1/128``.
* The host is the ECS container host ``169.254.170.2``.
* The host is an EKS container host: IPv4 ``169.254.170.23`` or IPv6
  ``fd00:ec2::23``.

.. code-block:: text

    # Allowed
    {PREFIX}_CONTAINER_CREDENTIALS_FULL_URI=https://credentials.example.com/credentials
    {PREFIX}_CONTAINER_CREDENTIALS_FULL_URI=http://127.0.0.2/credentials
    {PREFIX}_CONTAINER_CREDENTIALS_FULL_URI=http://[::1]/credentials
    {PREFIX}_CONTAINER_CREDENTIALS_FULL_URI=http://169.254.170.23/credentials

    # Rejected
    {PREFIX}_CONTAINER_CREDENTIALS_FULL_URI=http://192.168.1.1/credentials
    {PREFIX}_CONTAINER_CREDENTIALS_FULL_URI=http://169.254.170.3/credentials

Authorization
=============

If the resolver finds an authorization token, it **MUST** send it in an
``Authorization`` header whose value is the token as is:

.. code-block:: http

    GET /credentials HTTP/1.1
    Host: 127.0.0.1
    Authorization: Basic c3RhdGljLXRva2Vu

The resolver **MUST** check that the token does not contain the ``\r\n``
newline sequence, which would break the HTTP request. The resolver **MAY** also
check that the token has the form ``<scheme> <value>``.

The resolver **MUST** read the following variables, in order of priority, to
find the token:

#. ``{PREFIX}_CONTAINER_AUTHORIZATION_TOKEN_FILE``
#. ``{PREFIX}_CONTAINER_AUTHORIZATION_TOKEN``

If neither variable is set, the request **MUST NOT** contain an
``Authorization`` header.

``{PREFIX}_CONTAINER_AUTHORIZATION_TOKEN_FILE``
-----------------------------------------------

The value is an **absolute** file path. The file contains the authorization
token in plain text. The resolver **MUST NOT** change, expand, or normalize the
path, and **MUST** use it as is to open the file.

The resolver **MUST** read the file again on every credentials request.

If the variable is set and the resolver cannot open or read the file for any
reason (the file does not exist, permissions deny access, the contents are
invalid), the resolver **MUST** fail to resolve. The resolver **SHOULD** report
the specific reason.

``{PREFIX}_CONTAINER_AUTHORIZATION_TOKEN``
------------------------------------------

The value is a static string that the resolver uses directly as the
authorization token.

Response
========

Success
-------

If the response has status code ``200``, the resolver **MUST** treat the body
as a JSON document and read the following members from it:

.. list-table::
    :header-rows: 1
    :widths: 25 25 50

    * - Name
      - Type
      - Description
    * - ``AccessKeyId``
      - string
      - The access key ID of the credentials.
    * - ``SecretAccessKey``
      - string
      - The secret access key of the credentials.
    * - ``Token``
      - string
      - The session token of the credentials.
    * - ``AccountId``
      - string
      - The ID of the account that the credentials belong to.
    * - ``Expiration``
      - string (:rfc:`3339` timestamp)
      - The time at which the credentials expire.

The resolver returns these values as the retrieved credentials. The resolver
**MUST NOT** fail to resolve because the body contains members that are not
listed above.

.. code-block:: json

    {
        "AccessKeyId": "example-access-key-id",
        "SecretAccessKey": "example-secret-access-key",
        "Token": "example-session-token",
        "AccountId": "123456789012",
        "Expiration": "2023-06-30T00:00:00.000Z"
    }

Error
-----

If the response has a status code other than ``200``, the resolver **MUST** fail
to resolve. The resolver **SHOULD** include the HTTP status code in the error
metadata that the client defines.

If the body of an error response is a JSON document, the resolver **MAY** read
the following members from it and return them as error metadata:

.. list-table::
    :header-rows: 1
    :widths: 25 25 50

    * - Name
      - Type
      - Description
    * - ``Code``
      - string
      - A human-readable error code.
    * - ``Message``
      - string
      - A human-readable error message.

Security considerations
=======================

An attacker who can spoof the endpoint that vends credentials can redirect the
client's calls to an unintended account and possibly leak data. The resolver
limits this risk by sending plain HTTP requests only to hosts that are routable
or configurable from the machine that runs the client. An attacker who wants to
point the client at a malicious remote endpoint, or at a loopback endpoint,
needs control of that machine to set the variables. The link-local hosts that
the resolver accepts are reserved for container compute environments.

Credentials from this resolver expire. Clients cache and refresh them as
described in :ref:`sigv4-identity-resolvers-refresh`.

Test cases
==========

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `http-credentials-request-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/http-credentials-request-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/http-credentials-request-tests.schema.json>`__:
  HTTP credentials provider request construction cases: URI resolution, host
  validation, and the Authorization header. 11 tests.
* `http-credentials-response-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/http-credentials-response-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/http-credentials-response-tests.schema.json>`__:
  HTTP credentials provider response handling cases: success deserialization and
  error responses. 5 tests.
