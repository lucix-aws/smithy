.. _aws-client-customizations-static-stability:

================
Static stability
================

A client that sources credentials from the AWS EC2 Instance Metadata
Service (IMDS) keeps using those credentials after their ``Expiration`` time.
During some disruptions, the credentials stored in IMDS are not updated and a
refresh returns the same credentials, which are past their expiration time.
AWS services can continue to accept recently expired credentials during such a
disruption, so the service, and not the client, decides whether the
credentials are still valid. A client that refuses to send requests with
expired credentials turns an impairment of the credential source into
failures of every request.

This page applies only to credentials that come from IMDS, described in
:ref:`IMDS credentials
<aws-identity-resolvers-imds>`. A client SHOULD NOT apply it to other
credential sources, such as credentials from a web identity or from a
process. A client applies the behavior without any configuration from the
caller.

Using expired credentials
=========================

When a client uses credentials from IMDS, it MUST ignore the ``Expiration``
time that IMDS returned. While credentials are available, the client MUST send
every request the caller makes to the service. The service resolves the
validity of the credentials, and returns either a successful response or an
error. The client MUST handle that error in the same way as any other service
error.

A client that cannot get any credentials from IMDS, and has none cached,
follows its existing behavior for missing credentials. If the request to IMDS
times out, the client SHOULD follow its retry strategy for that request. If
IMDS has no credentials for the instance, the client reports a terminal
error to the caller.

Refreshing credentials
======================

A client MAY refresh credentials from IMDS at any time during their lifetime.

When the credentials expire, the client SHOULD attempt to refresh them
immediately and once, whatever the time of the last refresh. If the refresh
returns credentials that are also expired, the client MUST wait between 5 and
10 minutes before it attempts another refresh. The wait SHOULD be a
uniformly random time in that interval, unless the client already defines a
more suitable default.

A failure of a refresh MUST NOT prevent the client from using the credentials
it already has. This includes read timeouts and error responses from IMDS. The
client MAY retry the failed refresh with its configured retry policy.

Credential chain
================

A client that resolves credentials with a chain of providers SHOULD keep using
IMDS credentials once the chain selects them. The client SHOULD NOT fall back
to another provider until a service returns an error that is not retryable.

Logging
=======

When a client starts to use expired credentials, it MUST log a message that
says so. The message SHOULD state that the client uses expired credentials for
stability, and when the next refresh is attempted. Suggested wording:

.. code-block:: text

    Attempting credential expiration extension due to a credential service
    availability issue. A refresh of these credentials will be attempted
    again in <n> minutes.

``<n>`` is the number of minutes until the next refresh.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `static-stability-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/static-stability-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/static-stability-tests.schema.json>`__:
  Cases for using IMDS credentials after their Expiration time, refresh failures
  and logging. 6 tests.
