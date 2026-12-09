.. _client-configuration-values:

====================
Configuration values
====================

A client can read the same setting from several sources. This page defines the
order in which a client consults those sources, the naming of a configuration
key in each source, and the conventions for the type of a configuration value.

A specification that adds a configuration key MUST define the name of the key
for every source that applies to it. Such a specification SHOULD follow the
naming, value, and precedence rules on this page. A specification that does not
follow them MUST state why where it introduces the key.

This page uses the placeholders ``{PREFIX}`` and ``{prefix}`` that
:ref:`client-configuration` defines.


-------
Sources
-------

Operation configuration
    Configuration that code passes for a single call of an operation.

Client configuration
    Configuration that code passes when it constructs a client. This can include
    configuration that applies to every client.

JVM system properties
    Configuration in the Java system properties of the process, for example
    ``-D{prefix}.region=us-west-2``. Only clients for JVM-based languages
    support this source.

Environment variables
    Configuration in the environment of the process, for example
    ``{PREFIX}_REGION=us-west-2``.

Configuration files
    Configuration in the shared configuration files, for example the ``config``
    and ``credentials`` files that AWS clients read. See
    :ref:`aws-client-customizations-config-files`.


------------------------------
Configuration value precedence
------------------------------

A client SHOULD support the following precedence order. When more than one
source defines a value, the source nearest the top of the table wins.

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Source
      - Note
    * - Operation configuration
      - Highest precedence
    * - Client configuration
      -
    * - JVM system properties
      - JVM-based languages only
    * - Environment variables
      -
    * - Configuration files
      - Lowest precedence


-----------------------
Configuration key names
-----------------------

A client SHOULD support the same key names for the same feature as other
clients, so that users of clients in several languages can move between them.

The name of a key depends on the design of the feature. A key SHOULD follow
these guidelines:

* A service-specific key in an environment variable or a configuration file
  SHOULD start with the name of the service, for example
  ``s3_do_something``. A key in client or operation configuration SHOULD NOT
  start with the service name, because the client already scopes it, for
  example ``do_something``.
* A key SHOULD NOT be added as a sub-property of a profile in a configuration
  file, for example under ``s3 =``.
* A key SHOULD control one logical feature. A key named ``enable_something``
  SHOULD enable a single feature.
* The name of a boolean key SHOULD start with ``disable`` for an opt-out feature
  and with ``enable`` for an opt-in feature. If the key is service-specific, the
  service name comes first, for example ``s3_disable_something``.

The following table shows one key in every source:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Source
      - Name
    * - Operation or client configuration
      - ``disableRequestCompression`` or ``disable_request_compression``,
        according to the naming conventions of the language
    * - JVM system property
      - ``{prefix}.disableRequestCompression``
    * - Environment variable
      - ``{PREFIX}_DISABLE_REQUEST_COMPRESSION``
    * - Configuration file
      - ``disable_request_compression``


Operation and client configuration
==================================

A client SHOULD name operation and client configuration keys according to the
naming conventions of its language. The names of a key in two clients MUST be
equal when you ignore spacing characters and letter case. For example,
``maxAttempts`` and ``max_attempts`` are equal.


JVM system properties
=====================

A system property SHOULD start with the lower-case prefix followed by a period,
and the rest of the name SHOULD be camel case. With the prefix ``{prefix}``,
``{prefix}.accessKeyId`` is a valid system property. A system property for
generic configuration or for a generic implementation MAY start with ``sdk.``,
``smithy.``, or another appropriate prefix instead.

A new system property MUST NOT conflict with an existing system property.


Environment variables
=====================

An environment variable name SHOULD use ``SCREAMING_SNAKE_CASE`` and SHOULD
start with the upper-case prefix followed by an underscore. With the prefix
``{PREFIX}``, ``{PREFIX}_REGION`` is a valid environment variable.


Configuration files
===================

A configuration file key MUST follow the rules in
:ref:`aws-client-customizations-config-files`. By convention, keys use
``snake_case``, and new keys SHOULD continue to use it. A key that carries the
prefix starts with the lower-case prefix followed by an underscore.


-------------------------
Configuration value types
-------------------------

The type of a value depends on the design of the feature. A value SHOULD follow
these guidelines:

* A value SHOULD be a boolean if the feature will only ever have two modes. A
  boolean value SHOULD default to ``false``, for example
  ``enable_something=false`` or ``disable_something=false``.
* Otherwise, a value SHOULD be an enumeration of down-cased values, for example
  ``do_something=downcased_value``. A client SHOULD NOT treat enumeration values
  as case-sensitive.
* A value MAY be free-form in rare cases when the feature requires it, for
  example the application identifier that a client adds to its ``User-Agent``
  header.

----------
Test cases
----------

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `configuration-precedence-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/client-configuration/tests/configuration-precedence-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/client-configuration/tests/configuration-precedence-tests.schema.json>`__:
  Configuration value precedence cases. 6 tests.
