.. _aws-client-customizations-configuration-values:

====================
Configuration values
====================

.. _aws-client-customizations-configuration-values-terms:

Terms
=====

- **Environment variable**: For example, ``AWS_REGION=us-west-2`` is an
  environment variable that sets the region to ``us-west-2``.
- **Configuration files**: Configuration declared in a ``~/.aws/config`` or
  ``~/.aws/credentials`` file.
- **JVM system properties**: For example, ``-Daws.region=us-west-2`` is a system
  property that sets the region to ``us-west-2``.
- **SDK Store**: Configuration specifically for the .NET SDK products running on
  the Windows operating system. This is typically a JSON file.

.. _aws-client-customizations-configuration-values-configuration-value-precedence:

Configuration value precedence
==============================

All AWS SDKs **SHOULD** support the precedence order defined in this section.

======================= ==========================
Source                  Description
======================= ==========================
Operation configuration Highest precedence
Client configuration    
JVM system properties   *JVM-based languages only*
Environment variables   
SDK Store               *.NET products only*
Configuration files     Lowest precedence
======================= ==========================

.. _aws-client-customizations-configuration-values-configuration-keys:

Configuration keys
==================

- Configuration keys **SHOULD NOT** be added to sub-properties in the shared
  config files, e.g. ``s3 =\n do_something``.

.. _aws-client-customizations-configuration-values-naming-jvm-system-properties:

Naming: JVM system properties
-----------------------------

For AWS specific configuration, JVM system properties **SHOULD** be prefixed by
``aws.`` and camel cased. For example, ``aws.accessKeyId`` is a valid system
property.

An up-to-date listing of all supported system properties is available
`here <https://docs.aws.amazon.com/sdkref/latest/guide/settings-reference.html#JVMSettings>`__.
New JVM system properties **MUST** be added to this guide and **MUST NOT**
conflict with existing system properties. Guidance on setting system properties
is available
`here <https://docs.aws.amazon.com/sdkref/latest/guide/jvm-system-properties.html>`__.

.. _aws-client-customizations-configuration-values-naming-sdk-store:

Naming: SDK Store
-----------------

SDK Store configuration keys **SHOULD** be "PascalCased" but with acronyms being
all uppercased. For example, ``AWSAccessKey`` is a valid SDK Store configuration
key.

More information about the SDK Store in .NET is available
`here <https://docs.aws.amazon.com/sdk-for-net/v3/developer-guide/sdk-store.html>`__.

.. _aws-client-customizations-configuration-values-naming-environment-variables:

Naming: Environment variables
-----------------------------

Environment variables **SHOULD** be prefixed with ``AWS_``. For example,
``AWS_REGION`` is a valid environment variable.

.. _aws-client-customizations-configuration-values-configuration-files:

Configuration files
-------------------

Configuration keys in these files must be named according to the rules defined
in the :doc:`configuration file
specification </aws/client-customizations/config-files>`. By
convention, these keys are snake_cased and **SHOULD** continue to be named in
this way.

Test cases
==========

The behavior on this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `configuration-precedence-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/configuration-precedence-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/configuration-precedence-tests.schema.json>`__:
  Which source a configuration value is resolved from when several sources set it. 6 tests.
