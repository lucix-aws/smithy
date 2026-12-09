.. _aws-client-customizations-retries:

=======
Retries
=======

AWS clients implement the :ref:`standard <retry-strategies-standard>` and
:ref:`adaptive <retry-strategies-adaptive>` retry strategies. This page
specifies what AWS clients add: the ``legacy`` mode, service-specific defaults,
the ``x-amz-retry-after`` header, the classification of AWS error codes, and the
AWS configuration names. The :ref:`retry header
<aws-client-customizations-retry-header>` page specifies headers that describe
each attempt to the service.

Retry modes
===========

A client supports the retry modes ``standard``, ``adaptive``, and ``legacy``.
``standard`` and ``adaptive`` select the strategy with that name. ``legacy`` is
the retry behavior that a client implemented before ``standard`` mode. This
behavior is not specified here. A client supports the value only to let callers
keep that earlier behavior. A client MUST use ``standard`` by default, and MUST
NOT use ``adaptive`` unless the caller selects it.

A client that does not support a requested retry mode, including ``legacy``,
SHOULD raise a configuration error when the client is constructed, unless
doing so would break existing callers.

Service defaults
================

The base delay ``x`` in :ref:`retry-strategies-standard-backoff` is 0.025
seconds (25 ms) instead of 0.05 seconds when the last failure was not a
throttling error and the service is AWS DynamoDB or AWS DynamoDB Streams. With
``b`` fixed at 1, retries after consecutive non-throttling errors from AWS
DynamoDB wait 0.025, 0.05, and 0.1 seconds. The default for ``max_attempts``
for these services is 4. Every other service uses 3.

Long-polling operations
=======================

If a model does not carry the ``longPoll`` trait, a client SHOULD treat these
operations as long-polling:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Service
      - Operation
    * - AWS SQS
      - ``ReceiveMessage``
    * - AWS Step Functions
      - ``GetActivityTask``
    * - AWS SWF
      - ``PollForActivityTask``
    * - AWS SWF
      - ``PollForDecisionTask``

Successful invocations
======================

A response with a status code from 200 to 299 that carries an error in its
body, as AWS S3 does for some failures, MUST be treated as not successful.

``x-amz-retry-after`` header
============================

If a response includes the ``x-amz-retry-after`` header, the client MUST
incorporate it into the backoff calculation. The value is an integer
(``[0-9]+``) that gives a delay in milliseconds, so ``x-amz-retry-after: 20``
requests a delay of 20 milliseconds. A client MUST NOT apply jitter to this
value, because the service applies it.

The client MUST sleep for the header value, bounded below by ``t_i`` and above
by ``5 + t_i`` seconds:

.. code-block:: python

    min_retry_after_duration = t_i      # jittered backoff, in seconds
    max_retry_after_duration = 5 + t_i

    backoff_duration = ms_to_seconds(header['x-amz-retry-after'])
    backoff_duration = max(min_retry_after_duration, backoff_duration)
    backoff_duration = min(max_retry_after_duration, backoff_duration)

``MAX_BACKOFF`` MUST NOT be applied to this duration.

A client MUST ignore an invalid value, such as one that is not an integer or
that exceeds the integer limit of the client, and fall back to the exponential
backoff. An invalid value MUST NOT cause the call to fail. A client SHOULD log
the parse failure at a level that is not enabled by default, such as
``DEBUG``.

A client MUST ignore the standard HTTP ``Retry-After`` header.

Error classification
====================

A client applies the :ref:`classification
<retry-strategies-error-classification>` of the retry strategies and adds the
lists in this section. For the lists, a client matches only the error code. The
status code and service columns in the tables are informational. An error that
matches any of the lists except clock skew and invalid credentials is
retryable. An error that matches the throttling list is also a throttling
error.

Throttling errors
-----------------

These error codes are throttling errors and are retryable:

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Status code
      - Error code
    * - 400
      - ``Throttling``
    * - 400
      - ``ThrottlingException``
    * - 400
      - ``ThrottledException``
    * - 400
      - ``RequestThrottledException``
    * - 400
      - ``TooManyRequestsException``
    * - 400
      - ``ProvisionedThroughputExceededException``
    * - 400
      - ``TransactionInProgressException``
    * - 503
      - ``RequestLimitExceeded``
    * - 509
      - ``BandwidthLimitExceeded``
    * - 400
      - ``LimitExceededException``
    * - 403
      - ``RequestThrottled``
    * - 503
      - ``SlowDown``
    * - 400
      - ``PriorRequestNotComplete``
    * - 502
      - ``EC2ThrottledException``

Transient errors
----------------

The transient errors in :ref:`retry-strategies-error-classification` apply. A
503 response with the error code ``SlowDown`` is a throttling error. These
errors are also retryable and are not throttling errors:

* A response with one of these error codes:

  .. list-table::
      :header-rows: 1
      :widths: 20 40 40

      * - Status code
        - Error code
        - Service
      * - 400
        - ``RequestTimeout``
        - AWS S3
      * - 200
        - ``InternalError``
        - AWS S3
      * - 408
        - ``RequestTimeoutException``
        - AWS Glacier

* The error code ``IDPCommunicationError`` from AWS STS. A client MUST treat
  it as a transient error only for AWS STS.

Clock skew errors
-----------------

A clock skew error is an error whose code can indicate that the signing
timestamp was wrong. It is retryable only when both of these are true:

* The client implements :ref:`clock skew correction
  <aws-client-customizations-clock-skew>`, and correction is not disabled.
* A skew was computed from that response, and its absolute value is greater
  than the skew detection threshold of 4 minutes.

If the threshold is not exceeded, or no skew could be computed, the error is
not retryable through this classification. These error codes are clock skew
errors:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Error code
      - Notes
    * - ``InvalidSignatureException``
      - Used by most services.
    * - ``SignatureDoesNotMatch``
      - Used by services with the ``awsQuery`` protocol.
    * - ``AuthFailure``
      - AWS EC2.
    * - ``RequestTimeTooSkewed``
      - AWS S3.
    * - ``AccessDeniedException``
      - Used by some services.

The code ``InvalidSignatureException`` is returned for both skewed and
otherwise wrong signatures, so a client does not distinguish definite from
possible clock skew errors. When a clock skew error is retryable, the client
adjusts the signing timestamp as the clock skew page specifies before it
retries. A clock skew retry consumes retry quota, with the cost ``RETRY_COST``,
and counts toward ``MAX_ATTEMPTS``.

Invalid credential errors
-------------------------

These error codes can indicate that the credentials used to sign the request
expired:

.. list-table::
    :header-rows: 1
    :widths: 20 80

    * - Status code
      - Error code
    * - 400
      - ``ExpiredToken``
    * - 400
      - ``InvalidToken``

A client SHOULD retry these errors only if it invalidates the cached
credentials and resolves the identity again for each attempt, as specified in
:ref:`credential refresh <sigv4-identity-resolvers-refresh>`. Without that, the
retry is signed with the same rejected credentials and cannot succeed.

Configuration
=============

.. list-table::
    :header-rows: 1
    :widths: 25 20 25 30

    * - Environment variable
      - Config file key
      - Default
      - Values
    * - ``AWS_MAX_ATTEMPTS``
      - ``max_attempts``
      - 3, or 4 for AWS DynamoDB and AWS DynamoDB Streams
      - Positive integers
    * - ``AWS_RETRY_MODE``
      - ``retry_mode``
      - ``standard``
      - ``legacy``, ``standard``, ``adaptive``

``max_attempts`` is the number of HTTP requests a client makes for one
invocation before it gives up. It includes the initial request, and it applies
in every retry mode. In ``legacy`` mode, the default is the default of the
earlier retry behavior of the client. The names are the AWS names of the
``{PREFIX}_MAX_ATTEMPTS`` and ``{PREFIX}_RETRY_MODE`` settings in
:ref:`retry-strategies`.

A client MUST resolve each value from these sources, from highest precedence
to lowest:

#. Client configuration. A client SHOULD let callers set both the retry mode
   and the maximum number of attempts when they construct the client. This
   specification does not name the client configuration.
#. The environment variable.
#. The shared config file, ``~/.aws/config``.
#. The default.

A client resolves each value independently. If the profile sets
``max_attempts`` to ``1`` and ``AWS_RETRY_MODE`` is ``adaptive``, the client
uses one attempt in ``adaptive`` mode.

A client that lets callers supply their own retry strategy MUST give that
strategy a higher precedence than all of these sources.

A client that reports feature identifiers in the :ref:`user agent
<aws-client-customizations-user-agent>` SHOULD report ``RETRY_MODE_LEGACY``,
``RETRY_MODE_STANDARD``, or ``RETRY_MODE_ADAPTIVE`` for an operation that
uses that retry mode.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `retry-aws-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-aws-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-aws-tests.schema.json>`__:
  AWS retry cases: throttling error codes, long-polling operations of AWS SQS,
  the AWS DynamoDB base delay and attempts, and the ``x-amz-retry-after``
  header. 11 tests.
