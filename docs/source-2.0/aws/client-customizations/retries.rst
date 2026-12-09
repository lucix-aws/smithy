.. _aws-client-customizations-retries:

=======
Retries
=======

AWS clients retry failed requests using one of two retry modes, ``standard``
and ``adaptive``. Both modes use truncated exponential backoff with jitter
and a retry quota that limits the number of retries a client makes while a
service is impaired. ``adaptive`` mode adds client-side rate limiting that
reacts to throttling responses. This page specifies the algorithms, the
classification of errors as retryable, and the configuration of retries.

The :ref:`retry guidance <client-guidance-retries>` describes a non-normative
architecture for retry strategies, retry tokens, and error metadata. A client
MAY implement the behavior on this page with any such architecture. The
:ref:`retry header <aws-client-customizations-retry-header>` page specifies headers
that describe each attempt to the service.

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
    code from 200 to 299. A response in that range that carries an error in
    its body, as AWS S3 does for some failures, MUST be treated as not
    successful.

The pseudocode on this page uses these conventions:

* ``a ^ b`` is ``a`` raised to the power ``b``.
* ``CamelCaseName`` is a main component of the retry process.
* ``_LeadingUnderscore`` is a part of a main component, scoped to its section.
* ``snake_case_name`` is a platform function such as ``time()`` or
  ``sleep()``. Both use seconds. ``time()`` returns the current time as
  fractional seconds.
* ``UPPER_SNAKE_CASE`` is a constant defined on this page. A client MAY let
  callers change these values, and MUST default to the values given here.

Retry modes
===========

A client supports these retry modes:

``standard``
    The retry behavior specified on this page. A client MUST use this mode by
    default.

``adaptive``
    ``standard`` mode with client-side rate limiting. A client MUST NOT use
    this mode unless the caller selects it.

``legacy``
    The retry behavior that a client implemented before ``standard`` mode.
    This behavior is not specified here. A client supports the value only to
    let callers keep that earlier behavior.

A client that does not support a requested retry mode, including ``legacy``,
SHOULD raise a configuration error when the client is constructed, unless
doing so would break existing callers.

Both ``standard`` and ``adaptive`` mode follow the same loop. ``GetSendToken``
and ``RequestBookkeeping`` differ between the modes, and the sections below
give both definitions.

.. code-block:: text

    MakeRequest() {
      attempts = 0
      loop {
        GetSendToken()
        response = SendHTTPRequest()
        RequestBookkeeping(response)
        if not Retryable(response)
          return response
        attempts += 1
        if attempts >= MAX_ATTEMPTS:
          return response
        if not HasRetryQuota(response)
          if IsLongPollingOperation():
            sleep(ExponentialBackoff(attempts - 1))
          return response
        sleep(ExponentialBackoff(attempts - 1))
      }
    }

``attempts`` MUST be scoped to a single invocation. It MUST start at zero for
each invocation.

Whenever the loop returns a response without retrying, the client SHOULD
record why in the request context: the maximum number of attempts was
reached, or the retry quota had insufficient capacity.

GetSendToken
------------

In ``standard`` mode, ``GetSendToken`` does nothing. In ``adaptive`` mode it
acquires a send token from the client-side rate limiter, as specified in
:ref:`client-side rate limiting <aws-client-customizations-retries-adaptive>`.

SendHTTPRequest
---------------

``SendHTTPRequest`` hands the request to the HTTP client. A client SHOULD NOT
close a connection because of the HTTP status code or the status of a
response, because closing connections during an outage can overload load
balancers. A service can require a connection to close by returning a
``Connection: close`` header, and a client MUST honor it.

When a client opens a new connection to retry a request, and the previous
response included ``Connection: close``, the client SHOULD use a different IP
address if possible. It can cycle through the addresses of the last DNS answer
when the answer had several records, or resolve the endpoint again.

A client SHOULD sign each retry request again instead of reusing the signature
of an earlier request.

RequestBookkeeping
------------------

When a response arrives, the client updates its state:

* The retry quota is updated if the invocation is successful. This applies to
  both modes.
* In ``adaptive`` mode, the maximum sending rate is updated according to the
  type of response.

Retryable
---------

``Retryable`` decides from the response alone whether a retry is allowed. The
number of attempts and the retry quota are not considered. A response is
retryable if it is classified as retryable in `Error classification`_. The
response attributes that matter are:

* A connection error, which is any failure to receive an HTTP response.
* The HTTP status code.
* The error code returned by the service.

A client MUST retry connection errors whether or not the operation is
idempotent.

HasRetryQuota
-------------

``HasRetryQuota`` acquires capacity from the retry quota, as specified in
`Retry quota`_. If the capacity is not available, the client MUST NOT retry
the request.

IsLongPollingOperation
----------------------

An operation is long-polling if it has the :ref:`longPoll trait
<longPoll-trait>`. A client MUST back off before returning a retryable
response from a long-polling operation even when ``HasRetryQuota`` fails, as
the pseudocode above shows. The backoff applies only in that case. A client
MUST NOT delay when the maximum number of attempts is reached, when the
invocation succeeds, or when the error is not retryable.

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

Exponential backoff
===================

``ExponentialBackoff(i)`` returns the number of seconds to sleep before retry
request ``i``, where ``i`` is ``0`` for the first retry. Passing ``attempts -
1`` in ``MakeRequest`` produces that numbering, and a client MUST NOT
introduce an off-by-one error here.

A client MUST use truncated binary exponential backoff with jitter:

.. code-block:: text

    b = random number such that 0 <= b <= 1
    r = 2
    x = a base delay that depends on the last failure and the service
    t_i = b * min(x * r ^ i, MAX_BACKOFF)

``MAX_BACKOFF`` MUST be 20 seconds. A client MUST apply it before the jitter
``b``. A client whose arithmetic can overflow when it computes ``r ^ i`` MUST
handle that case by falling back to ``MAX_BACKOFF``.

``x`` MUST be:

* 1 second, if the last failure was a throttling error.
* 0.05 seconds (50 ms), if the last failure was not a throttling error and the
  service is not AWS DynamoDB or AWS DynamoDB Streams.
* 0.025 seconds (25 ms), if the last failure was not a throttling error and
  the service is AWS DynamoDB or AWS DynamoDB Streams.

For example, with ``b`` fixed at 1, retries after consecutive non-throttling
errors wait 0.05, 0.1, 0.2, and 0.4 seconds. For AWS DynamoDB the same
sequence is 0.025, 0.05, and 0.1 seconds. After a throttling error the first
retry waits 1 second.

``x-amz-retry-after`` header
----------------------------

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

The retry behavior and the backoff depend on the type of the error. A client
classifies an error from the modeled ``retryable`` trait and from the fixed
lists in this section. For the lists, a client matches only the error code. The
status code and service columns in the tables are informational.

An error that matches any classification except clock skew and invalid
credentials is retryable. An error that matches the throttling list, or whose
modeled ``retryable`` trait sets ``throttling``, is also a throttling error.
Throttling errors use a longer base delay in `Exponential backoff`_ and a
lower cost in `Retry quota`_.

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

These are retryable and are not throttling errors:

* An I/O error that prevents the client from reading an HTTP response. This
  includes connect timeouts, read timeouts, and a server closing the
  connection without sending a response.
* A response with HTTP status code 500, 502, 503, or 504. A 503 response with
  the error code ``SlowDown`` is a throttling error.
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

Out of scope
------------

Some services define their own retry cases, such as retrying after an
endpoint discovery failure. A client that implements those cases MUST preserve
them. They are not classified on this page.

Retry quota
===========

The retry quota prevents retries that are unlikely to succeed. It holds
retry tokens. A retry consumes tokens, and a successful invocation returns
them. The scope of the quota, for example one per client or one per service
endpoint, is defined by the client.

The quota uses these constants. A client MUST default to these values:

.. list-table::
    :header-rows: 1
    :widths: 40 20 40

    * - Constant
      - Value
      - Meaning
    * - ``INITIAL_RETRY_TOKENS``
      - 500
      - Starting and maximum number of tokens.
    * - ``RETRY_COST``
      - 14
      - Tokens acquired for a retry after a non-throttling error.
    * - ``THROTTLING_RETRY_COST``
      - 5
      - Tokens acquired for a retry after a throttling error.
    * - ``NO_RETRY_INCREMENT``
      - 1
      - Tokens added when an invocation succeeds without retries.

The rules are:

* The quota does not apply to the initial request. It applies only to retry
  requests.
* Before each retry, the client acquires ``RETRY_COST`` tokens, or
  ``THROTTLING_RETRY_COST`` tokens if the last failure was a throttling error.
  If fewer tokens are available, the client MUST NOT retry.
* When an invocation succeeds after a retry, the client returns the tokens it
  acquired for the last retry. When an invocation fails, no tokens are
  returned.
* When an invocation succeeds without a retry, the client adds
  ``NO_RETRY_INCREMENT`` tokens.
* The number of tokens MUST NOT exceed ``INITIAL_RETRY_TOKENS``. A client MUST
  truncate any return that would exceed it.

.. code-block:: text

    _RetryQuotaInitialize()
      max_capacity = INITIAL_RETRY_TOKENS
      available_capacity = INITIAL_RETRY_TOKENS

    # Acquire tokens from the retry quota.
    HasRetryQuota(response)
      if is_throttle_error(response)
        capacity_amount = THROTTLING_RETRY_COST
      else
        capacity_amount = RETRY_COST

      if capacity_amount > available_capacity
        # Unable to acquire capacity.
        return false
      available_capacity = available_capacity - capacity_amount
      # Store capacity_amount so that it can be returned to the quota if the
      # invocation succeeds.
      return true

    # Return tokens to the retry quota. Called from RequestBookkeeping.
    _RetryQuotaRelease(response)
      # capacity_amount is the amount acquired for the last retry. It is
      # RETRY_COST, THROTTLING_RETRY_COST, or unset.
      if IsSuccess(response)
        if capacity_amount is unset
          available_capacity = available_capacity + NO_RETRY_INCREMENT
        else
          available_capacity = available_capacity + capacity_amount

For example, with a full quota and ``b`` fixed at 1, a first request that fails
with status 500 acquires 14 tokens (486 remain) and waits 0.05 seconds. If the
retry then succeeds, the 14 tokens return and the quota is back at 500. A first
request that fails with ``Throttling`` acquires 5 tokens (495 remain) and
waits 1 second.

The quota is shared by the invocations that use it, and so a client that runs
invocations concurrently MUST make the updates thread-safe. The attempt count
stays local to each invocation.

.. _aws-client-customizations-retries-adaptive:

Client-side rate limiting
=========================

This section applies only to ``adaptive`` mode. It limits the rate at which a
client sends requests, so that the client slows down when a service
throttles it. The limiter can delay both the initial request and the retry
requests of an invocation. Its state persists across invocations, because it
measures the sending rate of the whole client.

The design has these properties:

* Rate limiting has no effect until the client receives a throttling response.
* Retry quota and backoff keep working alongside it.
* It minimizes wasted requests, which are requests that fail in an invocation
  that eventually succeeds.

In ``adaptive`` mode the two steps of the loop are:

.. code-block:: text

    GetSendToken()
      _TokenBucketAcquire(REQUEST_COST)

    RequestBookkeeping()
      _RetryQuotaRelease()
      _UpdateClientSendingRate()

``REQUEST_COST`` is 1.

Send token bucket
-----------------

The limiter is a token bucket whose fill rate and capacity change over time.
When the client wants to send a request it acquires a token. If the bucket has
enough capacity, ``GetSendToken`` returns at once. Otherwise it either sleeps
until the bucket can supply a token or fails with an error that reports the
insufficient capacity. The client MUST let the caller configure which of the
two happens.

The state variables are:

``fill_rate``
    The rate at which tokens are added.
``max_capacity``
    The maximum capacity of the bucket.
``current_capacity``
    The current capacity of the bucket.
``last_timestamp``
    The last time the bucket was refilled.
``measured_tx_rate``
    The smoothed rate at which requests are sent.
``last_tx_rate_bucket``
    The last half-second time bucket that was used.
``request_count``
    The number of requests seen in the current time bucket.
``enabled``
    Whether the limiter is active.
``last_max_rate``
    The maximum rate when the client was last throttled.
``last_throttle_time``
    The time when the client was last throttled.

The constants and their defaults are:

.. list-table::
    :header-rows: 1
    :widths: 40 20 40

    * - Constant
      - Default
      - Meaning
    * - ``MIN_FILL_RATE``
      - 0.5
      - Lowest fill rate of the bucket.
    * - ``MIN_CAPACITY``
      - 1
      - Lowest capacity of the bucket.
    * - ``SMOOTH``
      - 0.8
      - Smoothing factor of the measured rate.
    * - ``BETA``
      - 0.7
      - Scale-back factor after a throttling response.
    * - ``SCALE_CONSTANT``
      - 0.4
      - How aggressively the rate grows after throttling.

``floor()`` is the mathematical floor, so ``floor(1.2) == 1``. ``time()``
includes sub-second resolution. The state starts as follows:

.. code-block:: text

    _ClientRateLimitingInitialize()
      fill_rate = unset
      max_capacity = unset
      current_capacity = 0
      last_timestamp = unset
      enabled = false
      measured_tx_rate = 0
      last_tx_rate_bucket = floor(time())
      request_count = 0
      last_max_rate = 0
      last_throttle_time = time()

The limiter is disabled until a throttling error is seen. Acquiring and
refilling work as follows:

.. code-block:: text

    _TokenBucketAcquire(amount)
      # Client-side rate limiting is not enabled until a throttling error.
      if not enabled
        return

      _TokenBucketRefill()
      # Check whether there is enough capacity for the requested amount.
      if amount <= current_capacity
        current_capacity = current_capacity - amount
      else
        sleep((amount - current_capacity) / fill_rate)
        current_capacity = current_capacity - amount
      return

    _TokenBucketRefill()
      timestamp = time()
      if last_timestamp is unset
        last_timestamp = timestamp
        return
      fill_amount = (timestamp - last_timestamp) * fill_rate
      current_capacity = min(max_capacity, current_capacity + fill_amount)
      last_timestamp = timestamp

    _TokenBucketUpdateRate(new_rps)
      # Refill at the current rate before changing to the new fill rate.
      _TokenBucketRefill()
      fill_rate = max(new_rps, MIN_FILL_RATE)
      max_capacity = max(new_rps, MIN_CAPACITY)
      # When scaling down, the current capacity cannot exceed max_capacity.
      current_capacity = min(current_capacity, max_capacity)

    _TokenBucketEnable()
      enabled = true

This pseudocode assumes one thread accesses the bucket at a time. A client
that supports concurrent use MUST ensure that the capacity never drops below
zero. For example, it can check the capacity again after sleeping.

Sending rate update
-------------------

After each response, ``_UpdateClientSendingRate`` measures the rate of the
client and calculates a new rate with a modified CUBIC algorithm. The measured
rate is an exponentially smoothed average that is updated in half-second
buckets:

.. code-block:: text

    _UpdateMeasuredRate()
      t = time()
      time_bucket = floor(t * 2) / 2
      request_count = request_count + 1
      if time_bucket > last_tx_rate_bucket
        current_rate = request_count / (time_bucket - last_tx_rate_bucket)
        measured_tx_rate = (current_rate * SMOOTH) + (measured_tx_rate * (1 - SMOOTH))
        request_count = 0
        last_tx_rate_bucket = time_bucket

The new rate then depends on whether the response is a throttling response:

.. code-block:: text

    _UpdateClientSendingRate(response)
      _UpdateMeasuredRate()

      if IsThrottlingError(response)
        if not enabled
          rate_to_use = measured_tx_rate
        else
          rate_to_use = min(measured_tx_rate, fill_rate)

        # fill_rate is the fill rate of the token bucket.
        last_max_rate = rate_to_use
        _CalculateTimeWindow()
        last_throttle_time = time()
        calculated_rate = _CUBICThrottle(rate_to_use)
        _TokenBucketEnable()
      else
        _CalculateTimeWindow()
        calculated_rate = _CUBICSuccess(time())

      new_rate = min(calculated_rate, 2 * measured_tx_rate)
      _TokenBucketUpdateRate(new_rate)

    _CalculateTimeWindow()
      # Only changes when last_max_rate changes, so it can be cached.
      _time_window = ((last_max_rate * (1 - BETA)) / SCALE_CONSTANT) ^ (1 / 3)

    _CUBICSuccess(timestamp)
      dt = timestamp - last_throttle_time
      calculated_rate = (SCALE_CONSTANT * ((dt - _time_window) ^ 3)) + last_max_rate
      return calculated_rate

    _CUBICThrottle(rate_to_use)
      calculated_rate = rate_to_use * BETA
      return calculated_rate

A throttling response reduces the maximum sending rate to 70% of the rate in
use. A successful response raises it along the cubic function. The cap of
twice the measured sending rate keeps the maximum rate from growing to a value
the client can never reach, while it still allows bursts. Transient errors do
not change the rate limiter.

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
earlier retry behavior of the client.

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

The behavior in this page is checked by these test suites. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `retry-adaptive-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-adaptive-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-adaptive-tests.schema.json>`__:
  Adaptive retry mode cases for the CUBIC rate calculations and the client
  sending rate. 3 tests.
* `retry-standard-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-standard-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/retry-standard-tests.schema.json>`__:
  Standard retry mode cases: attempt limits, retry quota, exponential backoff,
  throttling, long-polling operations and the x-amz-retry-after header. 20
  tests.
