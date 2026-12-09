.. _aws-client-libraries-dsql-auth-token:

==========================
AWS Aurora DSQL Auth Token
==========================

AWS Aurora DSQL clusters authenticate callers with a token that the client
generates locally, in the same way as the :ref:`AWS RDS auth token
<aws-client-libraries-rds-auth-token>`. The token is a presigned URL. A client MUST
provide a utility that generates this token from a set of inputs.

A client SHOULD keep the utility separate from the DSQL service client. This
avoids confusion with operations that make network calls and avoids name
clashes with operations that might be added to the service in the future.

The client MUST NOT validate a token by calling the service.

The utility uses AWS credentials to sign the token. The caller can provide
them, and the utility MAY default to the credentials resolved by the DSQL
client when the caller provides none.


Token types
===========

The utility generates two kinds of token. Each kind is a separate operation of
the utility, and each takes the same inputs.

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Token
      - ``Action`` query parameter
    * - Regular user token
      - ``DbConnect``
    * - Admin user token
      - ``DbConnectAdmin``


Inputs
======

Both operations MUST accept these inputs:

.. list-table::
    :header-rows: 1
    :widths: 25 75

    * - Input
      - Description
    * - Endpoint
      - The host name of the database cluster to connect to, for example
        ``peccy.dsql.us-east-1.on.aws``.
    * - Region
      - The region where the database cluster is located.
    * - Expiration
      - Optional. How long the token is valid, in seconds. The default is
        ``900``.

If the endpoint or region is not provided, the utility MUST fail with an error.


Token construction
==================

The utility MUST build a presigned URL from the inputs and remove the HTTP
scheme from the result. The query string of the URL MUST contain the ``Action``
parameter set to ``DbConnect`` or ``DbConnectAdmin``, according to the
operation called.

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
      - ``dsql``

The expiration input is the value of the ``X-Amz-Expires`` query parameter.

A token resembles a URL, but a caller does not use it as one. A caller passes
the token to the database driver as the password.

For example, a caller provides the endpoint ``peccy.dsql.us-east-1.on.aws``,
the region ``us-east-1``, the access key ``akid``, and the secret access key
``secret``. With the signing time ``2024-08-27T00:00:00Z`` and the default
expiration, the regular user token has this form:

.. code-block:: text

    peccy.dsql.us-east-1.on.aws/?Action=DbConnect&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=akid%2F20240827%2Fus-east-1%2Fdsql%2Faws4_request&X-Amz-Date=20240827T000000Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=<signature>

The admin user token differs in the ``Action`` parameter and in the signature:

.. code-block:: text

    peccy.dsql.us-east-1.on.aws/?Action=DbConnectAdmin&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=akid%2F20240827%2Fus-east-1%2Fdsql%2Faws4_request&X-Amz-Date=20240827T000000Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=<signature>


Verifying an implementation
===========================

An implementation SHOULD pass these checks:

* Calling either operation without an endpoint, or without a region, fails with
  an error that names the missing input.
* With the endpoint ``peccy.dsql.us-east-1.on.aws``, the region ``us-east-1``,
  an expiration of ``450``, the access key ``akid``, the secret access key
  ``secret``, and the signing time ``2024-08-27T00:00:00Z``, each token
  contains these substrings:

  * ``peccy.dsql.us-east-1.on.aws/?Action=DbConnect`` for the regular user
    token, or ``peccy.dsql.us-east-1.on.aws/?Action=DbConnectAdmin`` for the
    admin user token
  * ``X-Amz-Credential=akid%2F20240827%2Fus-east-1%2Fdsql%2Faws4_request``
  * ``X-Amz-Expires=450``
  * ``X-Amz-SignedHeaders=host``

* Neither token contains a scheme such as ``http://`` or ``https://``.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `dsql-auth-token-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/tests/dsql-auth-token-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/tests/dsql-auth-token-tests.schema.json>`__:
  Local generation of Aurora DSQL auth tokens for DbConnect and DbConnectAdmin
  with fixed credentials and a fixed signing time. 6 tests.
