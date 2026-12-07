.. _sigv4-identity-resolvers-process:

===================
Process credentials
===================

The process credentials resolver retrieves credentials by running an external
program and reading its standard output. It gives users a language-independent
way to supply credentials from sources that a client does not support directly,
for example a SAML identity provider, a keychain, or a multi-factor
authentication flow. Any client that supports the resolver can use the same
program.

A profile selects the program with the ``credential_process`` configuration key.
The key does not start with the prefix, so it is the same for every client.

.. code-block:: ini

    [profile devcreds]
    credential_process = /usr/local/bin/my-creds-helper

    [profile testcreds]
    credential_process = my-creds-keychain

A profile that sets ``credential_process`` uses this resolver, as described in
:ref:`sigv4-identity-resolvers-chain`.

Running the process
===================

The value of ``credential_process`` is either an absolute path or a base file
name. For a base file name, the client resolves the program through the
``PATH`` environment variable. The client does not need to start a shell to do
this. The ``execvpe(3)`` function on POSIX systems and process creation APIs
that do not use a shell perform this lookup themselves.

The path can contain spaces, escape sequences, and other conventions of the
operating system. Clients **MUST** let users launch the process with the path
conventions of their operating system.

The client and the process communicate over a text protocol. The client starts
the process and waits for it to write JSON to standard output.

Output format
=============

The process writes the credentials to standard output as a JSON document. The
``Version`` member **MUST** be the integer ``1``. It identifies the version of
the payload so that the payload can evolve. If a new payload structure is needed,
the version number changes and clients support both versions. Optional members
can be added to an existing version without a version change.

.. code-block:: json

    {
        "Version": 1,
        "AccessKeyId": "example-access-key-id",
        "SecretAccessKey": "example-secret-access-key",
        "SessionToken": "example-session-token",
        "Expiration": "2026-01-01T00:00:00Z",
        "AccountId": "123456789012"
    }

Version 1
---------

.. list-table::
    :header-rows: 1
    :widths: 25 15 60

    * - Member
      - Required
      - Description
    * - ``Version``
      - Yes
      - The integer ``1``.
    * - ``AccessKeyId``
      - Yes
      - The access key ID of the credentials.
    * - ``SecretAccessKey``
      - Yes
      - The secret access key of the credentials.
    * - ``SessionToken``
      - No
      - The session token of the credentials.
    * - ``Expiration``
      - No
      - An ISO 8601 timestamp for the time at which the credentials expire. It
        is only relevant when ``SessionToken`` is present.
    * - ``AccountId``
      - No
      - The ID of the account that the credentials belong to.

A process can return credentials that do not expire by omitting ``Expiration``:

.. code-block:: json

    {
        "Version": 1,
        "AccessKeyId": "example-access-key-id",
        "SecretAccessKey": "example-secret-access-key"
    }

If the output has no ``Expiration``, the client treats the credentials as long
term credentials that it does not refresh. Otherwise, the client treats them as
refreshable credentials and applies the behavior that it has for refreshable
credentials.

If the process retrieved credentials successfully, it **MUST** exit with status
code zero.

Errors
======

A process indicates that it could not retrieve credentials by exiting with a
non-zero status code. Because a user must explicitly configure the process, the
client **SHOULD NOT** continue with the next resolver in a chain. The error
stops credential resolution.

When a process exits with a non-zero status code, it **SHOULD** write an error
message to standard error, and the client **SHOULD** make that message available
to the user. The process **MUST NOT** write sensitive information to standard
error, to prevent that information from being logged.

Arguments
=========

A process that needs more information can receive it as command line
arguments, which is the recommended mechanism.

.. code-block:: ini

    [profile devcreds]
    credential_process = /usr/local/bin/my-creds-helper --hostname idp.example.com

Logging
=======

To prevent leaking secrets, clients **MUST NOT** log the standard output of the
process in any logging mode other than trace. Clients **MUST NOT** log the
process arguments in any logging mode other than trace.

Programmatic configuration
==========================

Clients **MAY** let users configure the process in code, specifying the command
to run. A client that does so **MUST** give users a way to pass parameters to
the command safely, to limit the risk of command injection. The following
mechanisms are approved:

#. The user specifies the command as a list of strings that the operating system
   uses directly to create the subprocess. Variables from the user then affect
   only a single parameter and not the whole command.
#. The user specifies the command as a list of strings, and the client escapes
   the parameters before it passes them to a sub-shell. The client **MUST** do
   the escaping with a mechanism that the language provides and that is known to
   be safe, instead of its own implementation.

Documentation for the client **SHOULD** encourage the list form over a single
command string, and the single-string form **SHOULD** be deprecated.

.. code-block:: text

    # Preferred
    command = ["path/to/script", "accessKeyId", "secretAccessKey"]

    # Deprecated
    command = "path/to/script accessKeyId secretAccessKey"

Commands that come from configuration files do not take user-supplied input, so
they do not need this protection.

Refresh behavior
================

Clients keep their existing caching, refresh timing, and refresh failure
behavior for this resolver. The behavior that
:ref:`sigv4-identity-resolvers-refresh` defines does not apply to it.
