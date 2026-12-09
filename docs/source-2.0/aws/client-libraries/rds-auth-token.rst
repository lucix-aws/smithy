.. _aws-client-libraries-rds-auth-token:

==================
AWS RDS Auth Token
==================

AWS RDS supports `IAM database authentication`_, in which a caller logs in
to a DB instance with an authentication token instead of a password. The token
is a presigned URL that the client generates locally. A client MUST provide a
utility that generates this token from a set of inputs.

A client SHOULD keep the utility separate from the RDS service client. This
avoids confusion with operations that make network calls and avoids name
clashes with operations that might be added to the service in the future.

The client MUST NOT validate a token by calling the service.

The utility uses AWS credentials to sign the token. The caller can provide
them, and the utility MAY default to the credentials resolved by the RDS
client when the caller provides none.


Inputs
======

The utility MUST accept these inputs:

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Input
      - Description
    * - Endpoint
      - The host name and port of the database to connect to, for example
        ``prod-instance.us-east-1.rds.amazonaws.com:3306``.
    * - Region
      - The region where the database is located.
    * - Username
      - The database user to log in as.
    * - Expiration
      - Optional. How long the token is valid, in seconds. The default is
        ``900``.

If the endpoint, region, or username is not provided, the utility MUST fail
with an error.


Token construction
==================

The utility MUST build a presigned URL from the inputs and remove the HTTP
scheme from the result. The query string of the URL MUST contain the ``Action``
parameter set to ``connect`` and the ``DBUser`` parameter set to the username.

The utility MUST use these static values when it signs the URL:

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Property
      - Value
    * - HTTP method
      - ``GET``
    * - Body
      - Empty
    * - Path
      - ``/``
    * - Signing name
      - ``rds-db``

The expiration input is the value of the ``X-Amz-Expires`` query parameter.

A token resembles a URL, but a caller does not use it as one. A caller passes
the token to the database driver as the password.

For example, a caller provides these inputs:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Input
      - Value
    * - Endpoint
      - ``prod-instance.us-east-1.rds.amazonaws.com:3306``
    * - Region
      - ``us-east-1``
    * - Username
      - ``peccy``
    * - Access key ID
      - ``akid``
    * - Secret access key
      - ``secret``

With the signing time ``2024-08-27T00:00:00Z`` and the default expiration, the
token is:

.. code-block:: text

    prod-instance.us-east-1.rds.amazonaws.com:3306/?Action=connect&DBUser=peccy&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=akid%2F20240827%2Fus-east-1%2Frds-db%2Faws4_request&X-Amz-Date=20240827T000000Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=c597c62a87de9174280571cea67bcecbaf0c0a979cff151de675c35276ff4e20


Verifying an implementation
===========================

An implementation SHOULD pass these checks:

* Calling the utility without an endpoint, without a region, or without a
  username fails with an error that names the missing input.
* With the endpoint ``prod-instance.us-east-1.rds.amazonaws.com:3306``, the
  region ``us-east-1``, the username ``peccy``, an expiration of ``450``, the
  access key ``akid``, the secret access key ``secret``, and the signing time
  ``2024-08-27T00:00:00Z``, the token contains all of these substrings:

  * ``prod-instance.us-east-1.rds.amazonaws.com:3306/?Action=connect&DBUser=peccy``
  * ``X-Amz-Credential=akid%2F20240827%2Fus-east-1%2Frds-db%2Faws4_request``
  * ``X-Amz-Expires=450``
  * ``X-Amz-SignedHeaders=host``

* The token does not contain a scheme such as ``http://`` or ``https://``.

.. _IAM database authentication: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `rds-auth-token-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/tests/rds-auth-token-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/tests/rds-auth-token-tests.schema.json>`__:
  Local generation of RDS IAM database authentication tokens with fixed
  credentials and a fixed signing time. 5 tests.
