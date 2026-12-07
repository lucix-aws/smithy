.. _client-configuration:

====================
Client configuration
====================

Clients read configuration from code, environment variables, and shared
configuration files. The pages in this section specify the file format, the
naming and precedence rules for configuration values, defaults modes, and
configured endpoint URLs.

Every client has a *prefix*. A client that does not define its own prefix uses
``SMITHY``. The documents in this section use two placeholders for the prefix:

* ``{PREFIX}`` is the upper-case prefix. It starts the names of environment
  variables, for example ``{PREFIX}_PROFILE``.
* ``{prefix}`` is the lower-case prefix. It starts the names of configuration
  file keys that carry the prefix, and it names the configuration directory.

Every client also has a *configuration directory*, ``~/.{prefix}``, that holds
a ``config`` file and a ``credentials`` file. With the default prefix, the
configuration directory is ``~/.smithy``. A client can choose its own prefix and
directory name. For example, AWS clients use the prefix ``AWS`` and the
directory ``~/.aws``.

Configuration file keys that do not start with the prefix, such as ``region``
and ``credential_process``, keep the same name for every prefix.

.. toctree::
    :maxdepth: 1

    config-files
    configuration-values
    defaults-modes
    endpoint-urls
