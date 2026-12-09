.. _sigv4-identity-resolvers-chain:

==============
Resolver chain
==============

A credentials resolver chain is the ordered list of resolvers and locations that
a client searches for credentials when the user did not pick a single resolver.
This page defines the chain mechanism, the relative precedence of the resolvers
in this section, and the canonical names of resolvers. The chain implements the
resolver chain idiom of the client guidance on identity and authentication
(``guides/client-guidance/identity-auth.md``): the chain tries each resolver in
sequence and returns the first successful result. AWS clients extend the chain
with AWS-specific resolvers, which
:ref:`aws-identity-resolvers-default-chain` defines.

Terms
=====

Credentials location
    A place where credentials can be read, directly or through one or more
    resolvers or locations. Examples are environment variables and a profile in
    a configuration file.

Credentials resolver
    A standardized mechanism that supplies credentials to a client.

Credentials resolver chain
    An ordered list of resolvers and locations that a client searches for
    credentials.

Chain behavior
==============

The chain asks each resolver for credentials in order and returns the first
credentials that a resolver supplies. A client does not need to support every
location. A client **MUST** ignore locations that it does not support.

If configuration disables a location or makes it unavailable, the client
**MUST** ignore the location. For example, the environment credentials resolver
does not apply when the environment variables that hold the credentials are not
set.

Precedence
==========

A client **SHOULD** search the following locations in the order below. The
numbers give relative order only. Resolvers for other locations, such as the
AWS-specific resolvers, take the positions that their own specifications define.

.. list-table::
    :header-rows: 1
    :widths: 10 30 60

    * - Order
      - Location
      - Description
    * - 1
      - Credentials set in code
      - Credentials that the user configured through code, command line
        parameters, a session object, or a client instance.
    * - 2
      - Environment variables
      - Credentials from the environment, as described in
        :ref:`sigv4-identity-resolvers-environment`.
    * - 3
      - Profile credentials
      - Static credentials from a profile, as described in
        :ref:`sigv4-identity-resolvers-profile`.
    * - 4
      - Profile process
      - A program that a profile names with ``credential_process``, as described
        in :ref:`sigv4-identity-resolvers-process`.
    * - 5
      - HTTP endpoint
      - An HTTP(S) endpoint that the environment names, typically from a
        container service, as described in
        :ref:`sigv4-identity-resolvers-http`.

New clients **MUST** follow this relative order. A client that users already
run in production **SHOULD NOT** change the order of its chain, because a
reordering can break existing users. It **SHOULD** adopt this order in a new
major version.

Profiles
========

A client that reads the configuration file and the credentials file separately
**SHOULD** merge the profiles and properties of both files, as
:ref:`aws-client-customizations-config-files` describes. A profile that appears several
times across files has its properties merged by the rules of that page.

A client that lets the user configure the location of a file for a profile
**MUST** look only at that location. It **MUST NOT** merge in properties or
profiles from other locations when the user configured a specific file.

Resolver names
==============

Features that refer to a resolver by name, such as selecting the source of the
credentials that a client uses to assume a role, need names that are the same in
every client. A client can implement a subset of the resolvers, but
**MUST NOT** use a canonical name for a resolver that behaves differently from
the one that this section defines.

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Canonical name
      - Resolver
    * - ``Environment``
      - The environment credentials resolver
        (:ref:`sigv4-identity-resolvers-environment`).
    * - ``SharedConfig``
      - Profile credentials that the configuration file defines
        (:ref:`sigv4-identity-resolvers-profile`).
    * - ``SharedCredentials``
      - Profile credentials that the credentials file defines
        (:ref:`sigv4-identity-resolvers-profile`).

Clients **MUST** treat resolver names case-insensitively. Clients **SHOULD**
still document and use the casing in the table. Clients **MUST NOT** accept
other transformations of a name, such as snake case.

Users can register resolvers of their own with their own names. A client
**MUST NOT** let a user override the name of a built-in resolver, because that
can create a security risk. Client documentation **MUST** tell users to start the
names of their own resolvers with the prefix ``custom``, so that new built-in
names added later do not break them. A client **MAY** enforce the prefix.

Resolvers that are specific to a cloud service define their canonical names
with the resolver. For the AWS-specific resolvers see
:ref:`aws-identity-resolvers`.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `credential-chain-precedence-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/credential-chain-precedence-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/credential-chain-precedence-tests.schema.json>`__:
  Credential provider chain precedence cases. 19 tests.
