================================
Additional Smithy specifications
================================

The following specifications provide additional features and functionality.
Each listed specification defines traits or shapes in a namespace that
start with ``smithy.*`` where "*" is anything other than ``api``.

.. toctree::
    :maxdepth: 1
    :caption: smithy.* specifications

    ai-traits
    contract-traits
    http-protocol-compliance-tests
    event-stream-protocol-compliance-tests
    smoke-tests
    waiters
    mqtt
    rules-engine/index
    protocols/index

The following specifications describe client behavior that is not tied to a
trait or shape. They use a configurable prefix for environment variables,
configuration keys, and the configuration directory. The default prefix is
``SMITHY``.

.. toctree::
    :maxdepth: 1
    :caption: Client specifications

    client-configuration/index
    identity-resolvers/index
    bearer-token-resolvers/index


.. seealso::

    * :doc:`../spec/index`
    * :doc:`../aws/index`
