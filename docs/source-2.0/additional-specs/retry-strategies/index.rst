.. _retry-strategies:

================
Retry strategies
================

A retry strategy decides whether a client sends a failed request again, and how
long it waits first. This section specifies two strategies, ``standard`` and
``adaptive``. Both use truncated exponential backoff with jitter and a retry
quota that limits the number of retries a client makes while a service is
impaired. ``adaptive`` adds client-side rate limiting that reacts to throttling
responses.

The :ref:`retry guidance <client-guidance-retries>` describes a non-normative
architecture for retry strategies, retry tokens, and error metadata. A client
MAY implement the behavior in this section with any such architecture.

.. toctree::
    :maxdepth: 1

    standard
    adaptive

Terms
=====

Operation invocation
    A single logical request made by a caller. In a client with one method per
    operation, this is one method call. An invocation can produce several HTTP
    requests when retries are necessary.

HTTP request
    A single request sent as part of an invocation. Requests are numbered from
    zero. The request numbered ``0`` is the initial request.

Retry request
    Any HTTP request of an invocation other than the initial request. It is
    semantically equivalent to the earlier requests of the invocation, but its
    headers and signature can differ.

Successful invocation
    An invocation whose last HTTP request received a response with a status
    code from 200 to 299. A response in that range that a specification
    classifies as an error, for example because it carries an error in its
    body, MUST be treated as not successful.

The pseudocode in this section uses these conventions:

* ``a ^ b`` is ``a`` raised to the power ``b``.
* ``CamelCaseName`` is a main component of the retry process.
* ``_LeadingUnderscore`` is a part of a main component, scoped to its section.
* ``snake_case_name`` is a platform function such as ``time()`` or
  ``sleep()``. Both use seconds. ``time()`` returns the current time as
  fractional seconds.
* ``UPPER_SNAKE_CASE`` is a constant defined in this section. A client MAY let
  callers change these values, and MUST default to the values given here.

Strategies
==========

A client supports these retry strategies:

``standard``
    The strategy specified in :ref:`retry-strategies-standard`. A client MUST
    use this strategy by default.

``adaptive``
    The strategy specified in :ref:`retry-strategies-adaptive`. It is
    ``standard`` with client-side rate limiting. A client MUST NOT use this
    strategy unless the caller selects it.

A client that does not support a requested strategy SHOULD raise a
configuration error when the client is constructed, unless doing so would break
existing callers. A client that lets callers supply their own retry strategy
MUST give that strategy a higher precedence than every configuration source in
`Configuration`_.

.. _retry-strategies-error-classification:

Error classification
====================

The retry behavior and the backoff depend on the type of the error. A client
classifies an error from the modeled ``retryable`` trait and from the rules in
this section. A specification for a service or a protocol MAY add rules. Such a
specification MUST say whether each added rule makes an error retryable, a
throttling error, or both. For example, the AWS specification matches fixed
lists of error codes. See :ref:`aws-client-customizations-retries`.

An error that matches any classification is retryable. An error whose modeled
``retryable`` trait sets ``throttling``, or that an added rule marks as
throttling, is also a throttling error. Throttling errors use a longer base
delay in :ref:`retry-strategies-standard-backoff` and a lower cost in
:ref:`retry-strategies-standard-quota`.

Modeled retries
---------------

The :ref:`retryable trait <retryable-trait>` marks an error as retryable. When
its ``throttling`` member is ``true``, the error is also a throttling error.
A client MUST retry an error that has the trait, subject to the maximum number
of attempts and the retry quota.

.. code-block:: smithy

    @error("server")
    @retryable
    @httpError(503)
    structure ServiceUnavailableError {}

    @error("client")
    @retryable(throttling: true)
    @httpError(429)
    structure ThrottlingError {}

Transient errors
----------------

These are retryable and are not throttling errors:

* An I/O error that prevents the client from reading an HTTP response. This
  includes connect timeouts, read timeouts, and a server closing the
  connection without sending a response.
* A response with HTTP status code 500, 502, 503, or 504.

Out of scope
------------

Some services define their own retry cases, such as retrying after an
endpoint discovery failure. A client that implements those cases MUST preserve
them. They are not classified here.

Configuration
=============

.. list-table::
    :header-rows: 1
    :widths: 25 20 25 30

    * - Environment variable
      - Config file key
      - Default
      - Values
    * - ``{PREFIX}_MAX_ATTEMPTS``
      - ``max_attempts``
      - 3
      - Positive integers
    * - ``{PREFIX}_RETRY_MODE``
      - ``retry_mode``
      - ``standard``
      - ``standard``, ``adaptive``

The placeholders ``{PREFIX}`` and ``{prefix}`` are defined in
:ref:`client-configuration`. The key ``retry_mode`` keeps its name for
compatibility with existing clients, and it selects the retry strategy.

``max_attempts`` is the number of HTTP requests a client makes for one
invocation before it gives up. It includes the initial request, and it applies
to every retry strategy. A specification for a service MAY define a different
default for that service.

A client MUST resolve each value from the sources, and in the precedence, that
:ref:`client-configuration-values` defines. A client SHOULD let callers set both
the retry strategy and the maximum number of attempts when they construct the
client. A client resolves each value independently. If a profile sets
``max_attempts`` to ``1`` and the retry mode is ``adaptive``, the client uses
one attempt with the ``adaptive`` strategy.
