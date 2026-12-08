.. _sigv4-identity-resolvers-profile:

===================
Profile credentials
===================

The profile credentials resolver reads static credentials that a user wrote into
a profile of the configuration file or the credentials file. The client takes the
profile from the files that :ref:`aws-client-customizations-config-files` describes: the
format, the file locations, and how a client merges profiles that appear in both
files. Both files support the properties on this page.

The resolver uses the profile that the user selected in code or through the
``{PREFIX}_PROFILE`` environment variable. If the user selected none, it uses the
profile named ``default``.

Properties
==========

Property keys are case-insensitive.

.. list-table::
    :header-rows: 1
    :widths: 35 65

    * - Property
      - Description
    * - ``{prefix}_access_key_id``
      - The access key ID of the credentials.
    * - ``{prefix}_secret_access_key``
      - The secret access key of the credentials.
    * - ``{prefix}_session_token``
      - The session token of temporary credentials.
    * - ``role_arn``
      - A role that the client assumes to obtain credentials. The assume role
        resolver handles profiles that set this property.

Credential forms
================

The resolver supports two forms of static credentials.

Basic credentials
    A fixed access key ID and secret access key that authenticate the entity
    that makes the request. These are usually long-term credentials. The
    resolver uses them when the profile sets ``{prefix}_access_key_id`` and
    ``{prefix}_secret_access_key`` and does not set ``role_arn`` or
    ``{prefix}_session_token``.

Session credentials
    Temporary credentials that include a session token, for example credentials
    that came from assuming a role. The resolver uses them when the profile sets
    ``{prefix}_access_key_id``, ``{prefix}_secret_access_key``, and
    ``{prefix}_session_token`` and does not set ``role_arn``.

A profile that sets ``role_arn`` is a role-based profile. Role-based credentials
have the highest priority, so the client resolves such a profile with the
assume role resolver regardless of the other properties in the profile.

When the profile has a session token, the resolver **MUST** return it as part of
the credentials. Clients **MUST NOT** log the values of these properties.

Examples
========

Basic credentials in the credentials file:

.. code-block:: ini

    [default]
    {prefix}_access_key_id = example-access-key-id
    {prefix}_secret_access_key = example-secret-access-key

Session credentials in the configuration file:

.. code-block:: ini

    [profile temporary]
    {prefix}_access_key_id = example-access-key-id
    {prefix}_secret_access_key = example-secret-access-key
    {prefix}_session_token = example-session-token
