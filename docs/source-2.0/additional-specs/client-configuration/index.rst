.. _client-configuration:

====================
Client configuration
====================

Clients read configuration from code, JVM system properties, environment
variables, and configuration files. The page in this section specifies the
naming, precedence, and type rules for configuration values.

Every client has a *prefix*. A client that does not define its own prefix uses
``SMITHY``. The page in this section uses two placeholders for the prefix:

* ``{PREFIX}`` is the upper-case prefix. It starts the names of environment
  variables, for example ``{PREFIX}_REGION``.
* ``{prefix}`` is the lower-case prefix. It starts the names of configuration
  file keys and JVM system properties that carry the prefix.

Configuration file keys that do not start with the prefix, such as ``region``
and ``credential_process``, keep the same name for every prefix. AWS clients use
the prefix ``AWS``. The format and location of their configuration files are
specified in :ref:`aws-client-customizations-config-files`.

.. toctree::
    :maxdepth: 1

    configuration-values
