.. _bearer-token-resolvers-environment:

==========================
Environment bearer tokens
==========================

A client can read a bearer token for a service from an environment variable
named after that service and use it for operations that use the
:ref:`httpBearerAuth trait <httpBearerAuth-trait>`. A customer sets one
environment variable and needs no other client configuration. This page defines
which services the behavior applies to, the variable name, what the client does
when the variable is set, and how the token is validated.

The resulting token resolver is a token resolver as defined in
:ref:`bearer-token-resolvers-tokens`.


Scope
=====

The behavior applies to a service that has the ``smithy.api#httpBearerAuth``
trait and that the client's product designates for it. A client MUST apply the
behavior by default to every such service, and MUST do so without requiring
code changes in the application.

Clients for AWS services designate the services whose ``aws.auth#sigv4`` trait
has the ``name`` ``bedrock``. See :ref:`aws.auth#sigv4-trait`.


Variable name
=============

The variable is named ``{PREFIX}_BEARER_TOKEN_<SERVICE>``. ``<SERVICE>`` is
derived from the ``name`` property of the service's ``aws.auth#sigv4`` trait
(the signing name). A client MUST apply the following transformation: replace
every space and dash (``-``) with an underscore (``_``), and uppercase all
letters.

The token applies to the signing name, not to an individual client. Every
client whose service has the same signing name reads the same variable, so the
variable is not keyed on the service's ``aws.api#service`` ``sdkId``.

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Signing name
      - Variable
    * - ``bedrock``
      - ``{PREFIX}_BEARER_TOKEN_BEDROCK``
    * - ``redshift-data``
      - ``{PREFIX}_BEARER_TOKEN_REDSHIFT_DATA``

The second row illustrates the transformation for a signing name that contains a
dash.

A client on a runtime that has other established sources of environment-style
settings SHOULD also read the token from those sources, using the naming
convention of that source. When a client reads more than one source, it SHOULD
implement the token resolver as a chain that follows the runtime's normal
precedence rules for those sources.


Behavior when the variable is set
=================================

When the variable for the service is set to a non-empty value, the client MUST:

1. Configure authentication scheme selection to prefer
   ``smithy.api#httpBearerAuth``.
2. Configure a token resolver that returns the value of the variable as the
   token.

The preference in step 1 takes precedence over a general authentication scheme
preference setting from the environment or shared configuration, because the
service-specific token is the more specific setting.

When the variable is not set, the client MUST NOT change authentication scheme
selection or the token resolver.

Customers MUST be able to override this behavior. Explicit configuration for
the service provided by the customer in code, such as a token resolver or an
authentication scheme selection, takes precedence over the behavior defined
here, following the rules in :ref:`client-configuration-values`.

A customer who configures a token in code, rather than through the variable,
supplies two settings: a token resolver that returns the token, and a
preference for ``smithy.api#httpBearerAuth`` in authentication scheme selection.

The following shell script makes a client use the token with no further
configuration. Replace ``{PREFIX}`` with the client's prefix.

.. code-block:: sh

    #!/bin/bash
    export {PREFIX}_BEARER_TOKEN_BEDROCK=my-token
    ./my-application


Token validation
================

A client that already treats an empty configuration value as unset MUST treat an
empty value of this variable as unset.

Every other client MUST ensure that the token contains at least one character.
If the value is an empty string, the client MUST raise an error stating that it
cannot construct a valid bearer authorization header from the provided value.
The client MUST NOT perform any other validation of the token.


Expiration
==========

A token from the environment has no expiration. The client does not check it for
expiry and does not refresh it. The client sends the token, and the service
returns an error if the token is no longer valid.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `bedrock-token-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/bearer-token-resolvers/tests/bedrock-token-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/bearer-token-resolvers/tests/bedrock-token-tests.schema.json>`__:
  Service-specific environment bearer token cases for services with the bedrock
  SigV4 signing name. 5 tests.
