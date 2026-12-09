.. _bearer-token-resolvers-tokens:

=======================
Bearer token identities
=======================

A client authenticates operations of a service that uses the
:ref:`httpBearerAuth trait <httpBearerAuth-trait>` with a token identity. This
page defines the token identity, the resolvers that produce it, how a client
applies the token to a request, and how clients handle token expiration. The
``Identity`` and ``IdentityResolver`` contracts that these definitions build on
are described in :doc:`../../guides/client-guidance/identity-auth`.


Token identity
==============

A token identity is the identity type used with ``smithy.api#httpBearerAuth``
(``TokenIdentity`` in the identity guidance). It has two properties:

``token``
    The literal token string. Tokens are commonly base64 encoded, but no format
    is defined. A client MUST treat the value as an opaque string. A client
    MUST NOT introspect or decode the token, and MUST NOT validate it against a
    schema.

``expiration``
    An optional time at which the token expires. A client SHOULD use the same
    type for this property that it uses for the expiration of its other
    identities.

A client MAY represent a token with additional metadata, such as a refresh
timer or a source-specific refresh token. Every implementation MUST provide at
least the ``token`` and ``expiration`` properties.


Token resolvers
===============

A token resolver is an ``IdentityResolver`` of token identities. Resolution has
the three outcomes defined for identity resolvers. A resolver that finds no
token source returns a not-found result, and a resolver that encounters an
unrecoverable failure raises an error.

A client MUST support token resolver chains. A chain evaluates an ordered list
of token resolvers and returns the token identity from the first resolver that
returns one. When every resolver returns a not-found result, the chain returns a
not-found result. A chain MAY be a specialized token resolver, a separate
interface, a function, or another construct natural to the language. The
interfaces for token resolvers and chains SHOULD mirror the interfaces the
client uses for its other identity resolvers and resolver chains.

Static token resolver
---------------------

A static token resolver returns a fixed token string with an optional
expiration. It is not part of the default token resolver chain. A client MUST
let customers use a static token, either by configuring the resolver on the
client or by adding it to the token resolver chain.

Default token resolver chain
----------------------------

A client MUST provide a default token resolver chain that is used when no token
resolver is configured. The resolvers in the chain and their order are defined
by the product the client belongs to, and a product MAY add resolvers over
time.

Clients for AWS services start the default chain with the SSO token resolver,
which loads a cached token created by an SSO login. See
:ref:`aws-identity-resolvers-sso`.


Applying a token to a request
=============================

When an operation uses ``smithy.api#httpBearerAuth``, the client MUST resolve a
token from the configured token resolver or token resolver chain and use it to
authenticate the request. If no token is resolved, the client MUST raise an
error.

The client sets the ``Authorization`` header using the header form defined in
Section 2.1 of :rfc:`6750`. The value is the string ``Bearer `` followed by the
token. The client MUST replace any ``Authorization`` header already present on
the request. For a token ``mF_9.B5f-4.1JqM`` the request contains:

.. code-block:: http

    GET /resource HTTP/1.1
    Host: server.example.com
    Authorization: Bearer mF_9.B5f-4.1JqM

As described in Section 5.2 of :rfc:`6750`, a client MUST NOT apply bearer
authentication to a request bound for an ``http://`` endpoint. The client MUST
raise an error stating that the configured endpoint is invalid for the bearer
authentication scheme.


Client support requirements
===========================

A client MUST support the ``smithy.api#httpBearerAuth`` trait as part of
generic client generation, whether or not the service is an AWS service. A
client that supports explicit configuration of the authentication scheme MUST
accept ``smithy.api#httpBearerAuth`` as a value.

A client MUST support:

* Being configured with resolvers for more than one identity type, such as a
  token resolver and a credentials resolver.
* Services whose operations use different authentication schemes, such as
  ``aws.auth#sigv4`` for some operations and ``smithy.api#httpBearerAuth`` for
  others.
* Being initialized with resolvers for only a subset of the identity types that
  the service supports.


Token expiration and refresh
============================

A token identity without an expiration is used as is. The client does not check
it for expiry and does not refresh it.

The following requirements apply to a token resolver that obtains tokens that
expire and can be refreshed:

* The resolver MUST NOT return an expired token, and the client MUST attempt to
  refresh a token that is expired or about to expire.
* The client SHOULD define a refresh window and SHOULD attempt to refresh a
  token at least 5 minutes before its expiration time.
* If a refresh fails, the client MUST continue to use the existing token until
  it expires, and MUST continue to attempt a refresh while the token remains in
  the refresh window.
* The client MUST NOT attempt a refresh more than once every 30 seconds.
* If a token has passed its expiration time and cannot be refreshed, the client
  MUST raise an error stating that the token has expired.

A client that supports asynchronous refresh SHOULD use a refresh and retry
strategy that does not block operation calls, for example by eagerly
refreshing the token in the background.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `bearer-signing-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/bearer-token-resolvers/tests/bearer-signing-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/bearer-token-resolvers/tests/bearer-signing-tests.schema.json>`__:
  Bearer authorization header cases for resolved and missing tokens. 4 tests.
