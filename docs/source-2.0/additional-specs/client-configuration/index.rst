.. _client-configuration:

====================
Client configuration
====================

This specification defines conventions for:

- Naming of configuration keys for clients based on their source.
- When to use booleans, strings, or enums for configuration values.
- Configuration value resolution precedence across all clients.

.. _client-configuration-terms:

Terms
=====

- **Environment variable**: Configuration declared in the environment in which a
  process runs.
- **JVM system properties**: Configuration declared in the Java system
  properties.
- **Client configuration**: Configuration declared programmatically in the
  client for a specific service client. This may include global configuration
  for all service clients.
- **Operation configuration**: Configuration declared programmatically in the
  client when calling a specific operation on a client.
- **Camel case**: e.g. camelCase. `see
  Wikipedia <https://en.wikipedia.org/wiki/Camel_case>`__ for more information.
- **Snake case**: e.g. snake_case. `see
  Wikipedia <https://en.wikipedia.org/wiki/Snake_case>`__ for more information.
- **Pascal case**: e.g. PascalCase. `see
  Wikipedia <https://en.wikipedia.org/wiki/Camel_case#Variations_and_synonyms>`__
  for more information.

.. _client-configuration-configuration-value-precedence:

Configuration value precedence
==============================

All clients **SHOULD** support the precedence order defined in this section.

======================= ==========================
Source                  Description
======================= ==========================
Operation configuration Highest precedence
Client configuration    
JVM system properties   *JVM-based languages only*
Environment variables   Lowest precedence
======================= ==========================

.. _client-configuration-configuration-keys:

Configuration keys
==================

All clients **SHOULD** support the same configuration key names for the same
features, so that users of multiple clients and languages can easily switch
between them.

.. _client-configuration-configuration-key-guidelines:

Configuration key guidelines
----------------------------

Naming of configuration keys depends largely on the business requirements of the
design. However, there are some general guidelines that can be followed:

- Service specific configuration keys in environment variables and configuration
  files **SHOULD** be prefixed with the service name, e.g.
  ``myservice_do_something``. Client and operation configuration **SHOULD NOT**
  have this prefix as it is already scoped to the client, e.g. ``do_something``.
- Configuration keys **SHOULD** be scoped to a logical feature set to allow
  fine-tuned control within reason, e.g. ``enable_something`` should only ever
  enable a single feature.
- Boolean configuration values **SHOULD** be prefixed, after the service name if
  applicable, with "disable" for opt-out features and "enable" for opt-in
  features, e.g. ``myservice_disable_something``.

.. _client-configuration-naming-operation-and-client-configuration:

Naming: Operation and Client configuration
------------------------------------------

Operation configuration keys **SHOULD** be named according to each client
language's naming conventions. The name of a key **MUST** be equal across
clients when ignoring spacing characters and casing. For example,
``maxAttempts`` and ``max_attempts`` are considered equal.

.. _client-configuration-naming-jvm-system-properties:

Naming: JVM system properties
-----------------------------

JVM system properties for generic configuration and implementations **MAY** be
prefixed with ``sdk.``, ``smithy.``, or another appropriate prefix.

.. _client-configuration-naming-environment-variables:

Naming: Environment variables
-----------------------------

Environment variables **SHOULD** be SCREAMING_SNAKE_CASE.

.. _client-configuration-configuration-value-guidelines:

Configuration value guidelines
==============================

The type of configuration value depends largely on the business requirements of
the design. However, there are some general guidelines that can be followed:

- Configuration values **SHOULD** be booleans if there is confidence that the
  configuration value will only ever have two modes. Boolean values **SHOULD**
  always default to false, e.g. ``enable_something=false`` or
  ``disable_something=false``.
- Otherwise, configuration values **SHOULD** be enum values that are down-cased,
  e.g. ``do_something=downcased_value``. Config values **SHOULD NOT** be case
  sensitive.
- Configuration values **MAY** be free-form values in rare cases and when
  necessary, e.g. an application ID that a client sends to the service.
