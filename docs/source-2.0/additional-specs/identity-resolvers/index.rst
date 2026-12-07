.. _sigv4-identity-resolvers:

=============================
Credential identity resolvers
=============================

Identity resolvers that produce access key credentials (an access key ID, a
secret access key, and an optional session token) for clients that sign
requests with SigV4. Each resolver implements the generic ``IdentityResolver``
contract, including its resolver chain and caching idioms and ``invalidate()``,
from the client guidance on identity and authentication
(``guides/client-guidance/identity-auth.md``). Names of environment variables,
configuration file keys, and the configuration directory follow the prefix
convention below.

.. toctree::
    :maxdepth: 1

    environment-credentials
    http-credentials
    process-credentials
    profile-credentials
    credential-refresh
    resolver-chain

Prefix convention
=================

Every client has a *prefix*. The pages in this section use the placeholders
``{PREFIX}`` (upper case) and ``{prefix}`` (lower case) in place of fixed names.
The default prefix is ``SMITHY`` (``smithy``). AWS clients use ``AWS``
(``aws``).

.. list-table::
    :header-rows: 1
    :widths: 40 30 30

    * - Name form
      - Default prefix
      - AWS clients
    * - Environment variable ``{PREFIX}_NAME``
      - ``SMITHY_NAME``
      - ``AWS_NAME``
    * - Configuration file key ``{prefix}_name``
      - ``smithy_name``
      - ``aws_name``
    * - Configuration directory ``~/.{prefix}``
      - ``~/.smithy``
      - ``~/.aws``

The configuration directory holds a ``config`` file and a ``credentials`` file.
Configuration file keys that do not start with the prefix, such as
``credential_process``, are the same for every client.
