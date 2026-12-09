.. _retry-strategies-adaptive:

=======================
Adaptive retry strategy
=======================

The ``adaptive`` strategy is the :ref:`standard strategy <retry-strategies-standard>`
with client-side rate limiting. The limiter restricts the rate at which a
client sends requests, so that the client slows down when a service
throttles it. The limiter can delay both the initial request and the retry
requests of an invocation. Its state persists across invocations, because it
measures the sending rate of the whole client.

The design has these properties:

* Rate limiting has no effect until the client receives a throttling response.
* Retry quota and backoff keep working alongside it.
* It minimizes wasted requests, which are requests that fail in an invocation
  that eventually succeeds.

In ``adaptive`` the two steps of the loop are:

.. code-block:: text

    GetSendToken()
      _TokenBucketAcquire(REQUEST_COST)

    RequestBookkeeping()
      _RetryQuotaRelease()
      _UpdateClientSendingRate()

``REQUEST_COST`` is 1.

Send token bucket
=================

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
===================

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

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `retry-adaptive-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/retry-strategies/tests/retry-adaptive-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/retry-strategies/tests/retry-adaptive-tests.schema.json>`__:
  Adaptive retry strategy cases for the CUBIC rate calculations and the client
  sending rate. 3 tests.
