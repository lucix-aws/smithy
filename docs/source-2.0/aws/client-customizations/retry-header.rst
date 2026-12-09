.. _aws-client-customizations-retry-header:

=========================
Retry information headers
=========================

AWS clients add two headers to every HTTP request. ``amz-sdk-invocation-id``
identifies the operation invocation that produced the request, and
``amz-sdk-request`` describes the attempt: its number, the maximum number of
attempts, and the approximate time at which the client stops waiting for a
response. A service can use these headers to understand how clients retry, and
to discard a request that the client has already given up on.

In this page, an *invocation* is one logical operation call by a caller. An
invocation produces several HTTP requests when it is retried. See
:ref:`retries <aws-client-customizations-retries>` for the retry behavior that determines the
number of requests.

amz-sdk-invocation-id
=====================

The ``amz-sdk-invocation-id`` header is an opaque string that is unique to an
invocation. Every HTTP request of an invocation, including retries, MUST send
the same value.

The value is a Universally Unique Identifier (UUID) as defined in
:rfc:`4122`. It SHOULD be a version 4 UUID. A UUID of another version is
acceptable if it is unique for every invocation.

.. code-block:: text

    amz-sdk-invocation-id: 3dfe4f26-c090-4887-8c14-7bac778bca07

amz-sdk-request
===============

The ``amz-sdk-request`` header carries information about one HTTP request.
A client MUST generate its value again for every HTTP request, including each
retry.

The syntax is the following ABNF grammar, as defined in :rfc:`5234`. ``token``
and ``OWS`` are defined in :rfc:`7230`.

.. code-block:: abnf

    request-header = "amz-sdk-request:" OWS request-string OWS
    request-string = request-pair *( ";" SP request-pair )
    request-pair   = request-name "=" request-value
    request-name   = token
    request-value  = token

    request-pair   =/ ( "ttl=" ttl-value )
                    / ( "attempt=" 1*DIGIT )
                    / ( "max=" 1*DIGIT )
    ttl-value      = 4DIGIT 2DIGIT 2DIGIT "T" 2DIGIT 2DIGIT 2DIGIT "Z"

New request pairs can be added in the future. This page defines ``ttl``,
``attempt``, and ``max``.

.. code-block:: text

    amz-sdk-request: ttl=20190601T000011Z; attempt=2; max=3

attempt
-------

``attempt`` is the number of the current attempt for the invocation, starting
at 1. It is the attempt number, and not the number of retries. The first
request of an invocation sends ``attempt=1``.

max
---

``max`` is the maximum number of attempts for the invocation. A client MUST
omit it when the value is not known, for example when the caller supplies a
custom retry strategy.

ttl
---

``ttl`` is the approximate time at which the client stops waiting for a
response. A service can use it to discard a request whose ``ttl`` has passed,
so that it does not do work for a client that is no longer listening.

The value is approximate. Each client calculates it from the limits of its
platform and libraries. A client SHOULD omit ``ttl`` when it cannot calculate
the value accurately. A client SHOULD omit ``ttl`` for streaming operations.

For other operations, a client SHOULD calculate it as:

.. code-block:: text

    ttl = current_time + socket_read_timeout + estimated_skew

``current_time``
    The current time of the client.
``socket_read_timeout``
    The read timeout configured for the socket of the HTTP connection that
    carries the request.
``estimated_skew``
    The estimated difference between the clock of the service and the clock of
    the client, calculated as shown below.

The ``estimated_skew`` needs a response from the service. Until the client has
received at least one response from the service, it SHOULD omit ``ttl``.

The client serializes ``ttl`` as a UTC timestamp in the format of the
``X-Amz-Date`` header of SigV4 requests, ``YYYYmmddTHHMMSSZ``. This
corresponds to the ``strftime`` format ``%Y%m%dT%H%M%SZ``. For example,
``20190521T195215Z`` is 19:52:15 UTC on May 21, 2019.

Estimated skew
~~~~~~~~~~~~~~

The estimated skew accounts for clock differences between the client and the
service, and for network latency. Let ``ts`` be the value of the ``Date``
header of a response, and let ``tr`` be the local time at which the client
received that response. For request ``i``, the estimated skew is the
difference for the previous response:

.. code-block:: text

    skew_i = ts_(i-1) - tr_(i-1)

This difference includes the clock difference and the latency of sending the
response to the client. If the round trip time is symmetric, as in NTP, the
value correctly accounts for the time between the moment the client sends a
request and starts its read timeout, and the moment the service must send its
response for the client to receive it before that timeout expires.

Example
-------

A client reads for at most 10 seconds on each attempt, and waits one second
between attempts. Its clock is 10 minutes behind the clock of the service, and
the network is slow. The first request fails with a status code of 500. The
client sent it at ``00:00:00`` and received the response at ``00:00:05`` on its
own clock, and the response had the header ``Date: Sat, 01 Jun 2019 00:10:03
GMT``.

The estimated skew is ``00:10:03 - 00:00:05 = 00:09:58``. The client sends the
second request at ``00:00:06``. Its ``ttl`` is ``00:00:06 + 10 seconds +
00:09:58 = 00:10:14``, so the headers are:

.. code-block:: text

    amz-sdk-invocation-id: 3dfe4f26-c090-4887-8c14-7bac778bca07
    amz-sdk-request: ttl=20190601T001014Z; attempt=2; max=3

The first request of the invocation has no ``ttl``, because the client has not
yet seen a response:

.. code-block:: text

    amz-sdk-invocation-id: 3dfe4f26-c090-4887-8c14-7bac778bca07
    amz-sdk-request: attempt=1; max=3

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `retry-header-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-header-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-header-tests.schema.json>`__:
  Cases for the amz-sdk-invocation-id and amz-sdk-request request headers:
  attempt numbering, invocation identity and the ttl with clock skew. 3 tests.
