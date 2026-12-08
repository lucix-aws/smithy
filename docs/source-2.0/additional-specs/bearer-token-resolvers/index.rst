.. _bearer-token-resolvers:

======================
Bearer token resolvers
======================

This section defines how clients resolve and apply bearer tokens for services
that use the :ref:`httpBearerAuth trait <httpBearerAuth-trait>`. It covers the
token identity, token resolvers and resolver chains, token expiration, and
sourcing a token from the environment.

A client has a *prefix* that namespaces its environment variables and
configuration file keys. Environment variables take the form ``{PREFIX}_NAME``
in upper case, and configuration file keys that start with the prefix take the
lower-case form ``{prefix}_name``. The default prefix is ``SMITHY``
(``smithy``). Clients for AWS services use the prefix ``AWS`` (``aws``). Pages
in this section use the ``{PREFIX}`` and ``{prefix}`` placeholders.

.. toctree::
    :maxdepth: 1

    token-identities
    environment-bearer-tokens
