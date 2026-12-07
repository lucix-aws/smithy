.. _client-configuration-files:

===================
Configuration files
===================

A client loads shared configuration from two UTF-8 encoded text files in its
configuration directory (see :ref:`client-configuration`): a *configuration
file* and a *credentials file*. Both files hold named *profiles*. A profile is
a set of *properties* that a client uses when it runs under that profile name.
Both files accept every property, and they differ only in how profile names are
written.

The documents in this section use the placeholders ``{PREFIX}`` and
``{prefix}`` that :ref:`client-configuration` defines.

.. code-block:: ini

    [default]
    {prefix}_access_key_id = ACCESS_KEY_0
    {prefix}_secret_access_key = SECRET_KEY_0

    # My Profile
    [profile my-profile]
    {prefix}_access_key_id = ACCESS_KEY_1
    {prefix}_secret_access_key = SECRET_KEY_1
    dynamodb =
      endpoint_url = http://localhost:8000

In this example the ``default`` and ``my-profile`` profiles define different
``{prefix}_access_key_id`` and ``{prefix}_secret_access_key`` properties, and
``my-profile`` also defines a sub-property under ``dynamodb``.


-------------
File location
-------------

.. list-table::
    :header-rows: 1
    :widths: 20 40 40

    * - File
      - Default location
      - Location environment variable
    * - Configuration
      - ``~/.{prefix}/config``
      - ``{PREFIX}_CONFIG_FILE``
    * - Credentials
      - ``~/.{prefix}/credentials``
      - ``{PREFIX}_SHARED_CREDENTIALS_FILE``

A client MUST support the location environment variables. When a location
environment variable is set, its value replaces the default location.

A client MUST resolve a location that starts with ``~/``, or with ``~``
followed by the operating system's path separator, against the user's home
directory. A client determines the home directory by checking the following
sources in order and using the first one that is set:

1. (All platforms) The ``HOME`` environment variable.
2. (Windows) The ``USERPROFILE`` environment variable.
3. (Windows) The ``HOMEDRIVE`` environment variable followed by the
   ``HOMEPATH`` environment variable.
4. (Optional) A language-specific function or variable for the home directory.

If a client cannot determine the platform, it MUST check ``USERPROFILE``,
``HOMEDRIVE``, and ``HOMEPATH`` on every platform. If a client can determine
the platform, it MUST NOT check them on platforms other than Windows.

If a location names another user's home directory, for example
``~username/.{prefix}/config``, a client SHOULD resolve the ``~username`` prefix
to the home directory of that user, for example
``/home/username/.{prefix}/config``.

If a file does not exist or cannot be opened at its configured location, a
client MUST treat it as an empty file. A client MUST NOT fall back to another
location.


-----------
File format
-----------

A file is a sequence of lines. Lines end with ``\n`` or ``\r\n``. The following
terms describe the content of a line:

.. list-table::
    :header-rows: 1
    :widths: 15 40 25 20

    * - Term
      - Definition
      - Regular expression
      - Example
    * - Line
      - A single piece of content between line breaks
      - ``[^\r\n]*``
      - ``# Comment``
    * - Whitespace
      - Spaces and tabs used for readability
      - ``[\t ]*``
      -
    * - Operator
      - A single symbol that separates parts of a line
      - Varies
      - ``=``
    * - Identifier
      - A reference that indexes a profile, section, or property
      - ``[A-Za-z0-9_\-/.%@:\+]+``
      - ``{prefix}_access_key_id``
    * - Value
      - An arbitrary value that an identifier indexes
      - ``.*``
      - ``us-east-1``

Every line is one of the following types:

.. list-table::
    :header-rows: 1
    :widths: 20 50 30

    * - Line type
      - Definition
      - Example
    * - Section definition
      - Starts a named set of properties.
      - ``[default]``, ``[profile my-profile]``
    * - Property definition
      - A key and value that belong to the current section. Keys are
        case-insensitive. Values are case-sensitive.
      - ``region = us-west-2``
    * - Property continuation
      - An indented line that continues the value of the previous property
        definition.
      - ``region = us-`` followed by an indented ``west-2``
    * - Comment line
      - Human-readable text that a client ignores.
      - ``# My Profile``
    * - Blank line
      - A line that contains only whitespace. A client ignores it.
      -

A client MUST ignore blank lines. Whitespace-only lines are permitted anywhere,
including between property continuations.


Comment lines
=============

A comment line starts with ``#`` or ``;``. The remainder of the line is the
comment body. A client MUST ignore comment lines.

Section definition lines and property definition lines can end with a comment.
The rules for where a comment starts differ by line type, and the sections
below describe them.


Property definitions
====================

.. code-block:: text

    Identifier Whitespace? = Whitespace? Value? Whitespace? (Whitespace CommentLine)?

A property definition consists of a key, an equals sign, and a value. A client
MUST remove whitespace around the key and around the value.

A comment on a property definition line MUST be preceded by whitespace. In
``key = my value ; Comment`` the value is ``my value``. A ``#`` or ``;`` that is
not preceded by whitespace is part of the value. In
``key = my value; Not a comment`` the value is ``my value; Not a comment``.

Property keys are case-insensitive. A file with ``REGION = us-east-1`` MUST
behave identically to a file with ``region = us-east-1``. A client SHOULD
convert keys to lower case when it parses a file and SHOULD convert keys to
lower case when it looks them up, so that later merging logic can compare keys
without regard to case.

.. list-table::
    :header-rows: 1
    :widths: 60 40

    * - Description
      - Line
    * - Property ``key`` with value ``my value``
      - ``key = my value``
    * - Same property with a comment
      - ``key = my value ; Comment``
    * - Property ``key`` with value ``my value; Failed Comment``
      - ``key = my value; Failed Comment``
    * - Same property with minimal spacing
      - ``key=my value``
    * - Same property with extra whitespace
      - ``key \t = \t my value \t``


Property continuations
======================

A property continuation line starts with whitespace and follows a property
definition or another continuation of that property. A client appends the
continuation to the value of the property, preceded by a newline character. For
example, ``region = us-`` followed by the indented line ``west-2`` gives
``region`` the value ``us-\nwest-2``.

.. code-block:: text

    Whitespace Value Whitespace?

A client MUST remove whitespace around a continuation line. A client MUST NOT
treat ``#`` or ``;`` in a continuation line as the start of a comment. The
comment text is part of the value. The indented line ``west-2 # Not a comment``
appends ``west-2 # Not a comment`` to the value.


Sub-properties
--------------

If a property definition has an empty value, the continuation lines that follow
it define *sub-properties* of that property instead of extending its value.
A sub-property line has the following form:

.. code-block:: text

    Whitespace Identifier Whitespace? = Whitespace? Value Whitespace?

A client MUST parse these lines as sub-properties even if it does not use any
sub-properties. A comment cannot be appended to a sub-property line. Everything
after the equals sign is part of the value, including ``#`` and ``;``.
A continuation of a sub-property is not supported.

.. code-block:: ini

    dynamodb =
      endpoint_url = http://localhost:8000
      other_key = value

A sub-property line can follow another sub-property line. A property definition
or a section definition ends the sub-properties of the current property. In the
following example, ``region`` is a property of the section and is not a
sub-property of ``dynamodb``:

.. code-block:: ini

    dynamodb =
      endpoint_url = http://localhost:8000
    region = us-west-2

A section can contain more than one property with sub-properties:

.. code-block:: ini

    s3 =
      endpoint_url = http://localhost:4567
    dynamodb =
      endpoint_url = http://localhost:8000

If a sub-property is defined more than once under the same property, the later
definition MUST be used.


Sections
========

A section definition starts a named set of properties. The properties that
follow it, up to the next section definition, belong to that section. A client
MUST allow whitespace around the brackets and around the section name. A
comment can follow the closing bracket with or without whitespace between them,
and a client MUST ignore it.

.. code-block:: text

    [ Whitespace? profile Whitespace Identifier Whitespace? ] Whitespace? CommentLine?

The following section types exist.

.. list-table::
    :header-rows: 1
    :widths: 20 40 40

    * - Section type
      - Definition in the configuration file
      - Definition in the credentials file
    * - Profile
      - ``[profile name]``, or ``[default]``
      - ``[name]``
    * - ``sso-session``
      - ``[sso-session name]``
      - Not valid
    * - ``services``
      - ``[services name]``
      - Not valid

Any amount of whitespace is permitted between the type keyword and the section
name.


Profiles
--------

In the configuration file, a profile definition MUST start with ``profile``,
except that the ``default`` profile MAY be written either as ``[default]`` or as
``[profile default]``. In the credentials file, a profile definition MUST NOT
start with ``profile``.

.. list-table::
    :header-rows: 1
    :widths: 40 30 30

    * - Description
      - Configuration file
      - Credentials file
    * - Profile named ``my-profile``
      - ``[profile my-profile]``
      - ``[my-profile]``
    * - Same profile with a comment
      - ``[profile my-profile]; Comment``
      - ``[my-profile]; Comment``
    * - Same profile with extra whitespace
      - ``[ \t profile \t my-profile \t ] \t``
      - ``[ \t my-profile \t ] \t``
    * - The default profile
      - ``[default]`` or ``[profile default]``
      - ``[default]``

If a client is not told which profile to use, it MUST use the profile named
``default``. The environment variable ``{PREFIX}_PROFILE`` MUST override the
default profile name.


The ``sso-session`` and ``services`` sections
---------------------------------------------

An ``sso-session`` section holds the properties of a named session that a
profile references to derive a token. The properties and the way a profile
references the section are defined in :ref:`aws-identity-resolvers-sso`.

A ``services`` section holds service-specific properties and is referenced from
a profile through the ``services`` property. The properties are defined in
:ref:`aws-client-customizations-endpoint-urls`.

A client MUST require an explicit name for these sections. A client MUST NOT
support a default ``sso-session`` or ``services`` section. If the name is empty,
a client MUST ignore the section and all of the properties that follow it.
These sections are valid only in the configuration file. A client MUST ignore
them in the credentials file.

.. list-table::
    :header-rows: 1
    :widths: 40 30 30

    * - Description
      - Configuration file
      - Credentials file
    * - Section named ``my-session``
      - ``[sso-session my-session]``
      - Invalid
    * - Same section with a comment
      - ``[sso-session my-session]; Comment``
      - Invalid
    * - Same section with extra whitespace
      - ``[ \t sso-session \t my-session \t ] \t``
      - Invalid
    * - Services section named ``my-services``
      - ``[services my-services]``
      - Invalid


----------------------
Invalid and edge cases
----------------------

Parse failures
==============

The following conditions MUST cause parsing to fail immediately:

* A line is not a blank line, a comment line, a section definition, a property
  definition, or a property continuation.
* A section definition has no closing ``]``.
* A property definition has no ``=``.
* A property definition has no key before the ``=``.
* A property definition appears before any section definition.
* A property continuation appears before any property definition in the current
  section.
* A sub-property line has no ``=``.
* A sub-property line has no key before the ``=``.

.. code-block:: ini

    region = us-east-1
    [default]

This file fails to parse because ``region`` is defined outside of a section.

.. code-block:: ini

    [default]
    region = us-

    [default]
      west-1

This file fails to parse because the continuation does not appear in the same
section as the property it continues.


Silently ignored content
========================

A client MUST ignore the following content and SHOULD log a warning for it, as
described in the logging requirements below.

* A section, with all of its properties, whose name is invalid. A profile name
  is invalid if it contains characters that do not match the Identifier regular
  expression, such as spaces. A profile name is also invalid if a non-default
  profile in the configuration file does not start with ``profile``, or if a
  profile in the credentials file starts with ``profile``.
* A property whose key contains characters that do not match the Identifier
  regular expression, such as spaces.
* An ``sso-session`` or ``services`` section with an empty name, and any
  ``sso-session`` or ``services`` section in the credentials file.


Duplicate content
=================

A client MUST resolve duplicates as follows.

Profiles duplicated in the same file
    A client MUST merge the properties of the duplicated profiles.

``[default]`` and ``[profile default]`` in the same configuration file
    These two definitions are not duplicates of each other, and a client MUST
    NOT merge them. A client MUST use the properties of ``[profile default]``
    and drop the properties of ``[default]``, regardless of the order of the
    definitions.

Profiles duplicated in the configuration and credentials files
    A client MUST merge the properties of the profile from both files. If both
    files define the same property for the profile, a client MUST use the value
    from the credentials file.

Properties duplicated in the same file and profile
    A client MUST use the later definition. Keys that differ only in case,
    such as ``REGION``, ``region``, and ``Region``, are duplicates.

``sso-session`` sections duplicated in the same file
    A client MUST merge the properties of the duplicated sections and use the
    later definition of any property that is defined more than once.

The following example shows a duplicated profile in one file:

.. code-block:: ini

    [default]
    {prefix}_access_key_id = ACCESS_KEY_0

    [default]
    {prefix}_secret_access_key = SECRET_KEY_1

The ``default`` profile has both ``{prefix}_access_key_id = ACCESS_KEY_0`` and
``{prefix}_secret_access_key = SECRET_KEY_1``.

The following example mixes ``[default]`` and ``[profile default]`` in one
configuration file:

.. code-block:: ini

    [default]
    {prefix}_access_key_id = ACCESS_KEY_0
    {prefix}_secret_access_key = SECRET_KEY_0
    region = us-west-1

    [profile default]
    {prefix}_access_key_id = ACCESS_KEY_1

    [profile default]
    {prefix}_secret_access_key = SECRET_KEY_1

    [default]
    region = us-west-1

The ``default`` profile has exactly ``{prefix}_access_key_id = ACCESS_KEY_1``
and ``{prefix}_secret_access_key = SECRET_KEY_1``. The first and fourth
definitions are dropped because ``[profile default]`` takes precedence over
``[default]``. The second and third definitions are merged.

The following example defines the same profile in both files:

.. code-block:: ini

    # Configuration file
    [default]
    {prefix}_access_key_id = ACCESS_KEY_0
    {prefix}_secret_access_key = SECRET_KEY_0
    region = us-west-1

    [profile default]
    {prefix}_access_key_id = ACCESS_KEY_1
    region = us-east-1

.. code-block:: ini

    # Credentials file
    [default]
    {prefix}_access_key_id = ACCESS_KEY_2
    {prefix}_secret_access_key = SECRET_KEY_2

The ``default`` profile has exactly ``{prefix}_access_key_id = ACCESS_KEY_2``,
``{prefix}_secret_access_key = SECRET_KEY_2``, and ``region = us-east-1``. The
configuration file contributes ``[profile default]`` and not ``[default]``, and
the credentials file overrides the configuration file.


Logging
=======

A client SHOULD log a warning when it ignores information in a profile because
of a syntax error. A client SHOULD log a warning in the following cases:

1. A profile is ignored because its declaration is invalid.
2. A profile property is ignored because it contains invalid characters.
3. A profile property is ignored because it is duplicated later in the profile.
4. A profile property in the configuration file is ignored because the
   credentials file defines it.
5. A ``[default]`` profile in a configuration file is ignored because the same
   file defines ``[profile default]``.
6. A language-specific feature is used that will not work with other clients
   because it deviates from this specification.

When parsing fails or a client logs a warning, the message SHOULD include the
line number and the context that a user needs to fix the file. A client MUST
NOT log value components such as comments or property values.


----------
Properties
----------

After a client loads the files, it reads properties from the selected profile.
Property keys are case-insensitive. This page defines the following property:

``region``
    The region that a client uses to construct the endpoint of a service and, for
    signature schemes that include a region, to sign requests.

The static credential properties of a profile, and the order in which a client
selects among the credential properties of a profile, are defined in
:ref:`sigv4-identity-resolvers-profile`. Other pages in this section define
``defaults_mode`` (:ref:`aws-client-customizations-defaults-modes`) and
``endpoint_url`` and ``ignore_configured_endpoint_urls``
(:ref:`aws-client-customizations-endpoint-urls`).
