.. _retry-strategies-standard:

=======================
Standard retry strategy
=======================

The ``standard`` strategy retries a failed request when the failure is
retryable, the invocation has attempts left, and the retry quota has capacity.
It waits between attempts with truncated exponential backoff and jitter. This
page specifies the retry loop, the backoff, and the retry quota. The
classification of errors is in :ref:`retry-strategies-error-classification`, and
the terms and conventions are in :ref:`retry-strategies`.

Retry loop
==========

Both ``standard`` and ``adaptive`` follow the same loop. ``GetSendToken`` and
``RequestBookkeeping`` differ between the strategies, and the sections below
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

In ``standard``, ``GetSendToken`` does nothing. In ``adaptive`` it acquires a
send token from the client-side rate limiter, as specified in
:ref:`retry-strategies-adaptive`.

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
  both strategies.
* In ``adaptive``, the maximum sending rate is updated according to the type
  of response.

Retryable
---------

``Retryable`` decides from the response alone whether a retry is allowed. The
number of attempts and the retry quota are not considered. A response is
retryable if it is classified as retryable in :ref:`error classification <retry-strategies-error-classification>`. The
response attributes that matter are:

* A connection error, which is any failure to receive an HTTP response.
* The HTTP status code.
* The error code returned by the service.

A client MUST retry connection errors whether or not the operation is
idempotent.

HasRetryQuota
-------------

``HasRetryQuota`` acquires capacity from the retry quota, as specified in
:ref:`retry-strategies-standard-quota`. If the capacity is not available, the client MUST NOT retry
the request.

IsLongPollingOperation
----------------------

An operation is long-polling if it has the :ref:`longPoll trait
<longPoll-trait>`. A client MUST back off before returning a retryable
response from a long-polling operation even when ``HasRetryQuota`` fails, as
the pseudocode above shows. The backoff applies only in that case. A client
MUST NOT delay when the maximum number of attempts is reached, when the
invocation succeeds, or when the error is not retryable.

If a model does not carry the ``longPoll`` trait, a specification for a service MAY
list operations that a client SHOULD treat as long-polling.

.. _retry-strategies-standard-backoff:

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
* 0.05 seconds (50 ms), if the last failure was not a throttling error.

A specification for a service MAY define a different base delay for that
service.

For example, with ``b`` fixed at 1, retries after consecutive non-throttling
errors wait 0.05, 0.1, 0.2, and 0.4 seconds. After a throttling error the first
retry waits 1 second.

.. _retry-strategies-standard-quota:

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

The quota is shared by the invocations that use it, so a client that runs
invocations concurrently MUST make the updates thread-safe. The attempt count
stays local to each invocation.

.. _aws-client-customizations-retries-adaptive:

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `retry-standard-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/retry-strategies/tests/retry-standard-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/retry-strategies/tests/retry-standard-tests.schema.json>`__:
  Standard retry strategy cases: attempt limits, retry quota and exponential
  backoff. 9 tests.
