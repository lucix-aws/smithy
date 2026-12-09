.. _aws-client-customizations-clock-skew:

=====================
Clock skew correction
=====================

AWS clients adjust the timestamp they use to sign a request when the clock of
the caller differs from the clock of the service. A service rejects a
signature whose timestamp is too far from its own time, so a caller with a
drifted clock cannot otherwise make successful requests. This page specifies
how a client measures the difference, how it applies the difference when it
signs and retries, how it keeps the value across operations, and how a caller
turns the behavior off. The :ref:`retries page <aws-client-customizations-retries>`
specifies which error codes cause a retry for clock skew.

Definitions
===========

Skew detection threshold
    The smallest absolute skew that a client treats as meaningful when it
    decides whether an error is related to clock skew. It is 4 minutes.

Maximum trusted request duration
    The longest time a request can take before the client discards the skew
    measurement from its response. It is 15 minutes. A response that arrives
    after more than 15 minutes does not have a trustworthy measurement, because
    the delay is indistinguishable from clock drift. This is not a limit on the
    skew itself: a client whose clock is off by hours or days is corrected as
    long as the response arrives promptly.

The two values are independent. The threshold decides whether an ambiguous
error is probably caused by clock skew. The maximum duration decides whether a
measurement can be trusted.

State
=====

ClientSkew
----------

A client MUST have a thread-safe state variable, ``ClientSkew``, that holds the
observed difference between the clock of the service and the clock of the
client. ``ClientSkew`` MUST start with a duration of zero.

AttemptSkew
-----------

At the start of each operation, the client MUST initialize a local
``AttemptSkew`` from ``ClientSkew``. ``AttemptSkew`` belongs to the retry loop
of the operation. Operations do not share it.

Per-attempt behavior
====================

On every attempt of the retry loop, the client:

* MUST sign the request with the time ``now() + AttemptSkew``.
* MUST compute a candidate skew from the ``Date`` header of the response.
* MUST discard the candidate if the response took too long or came from a
  cache, as described below.
* MUST record the candidate if it was not discarded, by setting
  ``AttemptSkew`` to the candidate and setting ``ClientSkew`` to
  ``AttemptSkew``.

The candidate skew is:

.. code-block:: text

    elapsed = timeResponseReceived - timeRequestSent
    midpoint = (timeRequestSent + timeResponseReceived) / 2
    candidateSkew = serverTime - midpoint

``serverTime`` is the value of the ``Date`` header. ``timeRequestSent`` and
``timeResponseReceived`` are the raw local times of the client, without any
skew adjustment, when it sent the request and when it received the response.
If the ``Date`` header is absent or cannot be parsed, there is no candidate.

The midpoint accounts for network transit time by assuming that the service
generated its ``Date`` value halfway through the round trip. It is the NTP
clock offset calculation of :rfc:`5905#section-8`, for the case where the
response carries a single server timestamp. Without it, the whole transit time
of the response would count as clock drift.

A client MUST discard the candidate in these cases:

* ``elapsed`` is greater than the maximum trusted request duration of 15
  minutes. A wrong skew from a delayed response matters only if applying it
  moves the signing time outside the validity window of the signature.
* The response has an ``Age`` header. The header (:rfc:`7234#section-5.1`)
  shows that an intermediate cache served the response. Caching proxies, such
  as AWS CloudFront, keep the ``Date`` header from the time they first
  received the response, which can be arbitrarily old. A skew derived from it
  does not reflect the drift between the client and the service.

The whole procedure for one attempt is:

.. code-block:: text

    on each attempt within the retry loop:

        # 1. sign using the current attempt skew
        signingTime = now() + AttemptSkew
        send the request signed at signingTime
        # timeRequestSent and timeResponseReceived are raw client time
        # (no skew applied) at send and at response receipt

        # 2. compute a candidate skew from the Date header
        if Date header is absent or unparseable:
            candidate = NONE
        else:
            elapsed   = timeResponseReceived - timeRequestSent
            midpoint  = (timeRequestSent + timeResponseReceived) / 2
            candidate = serverTime - midpoint

        # 3. discard if the request was too slow to trust the measurement
        if candidate != NONE and elapsed > 15 minutes:
            candidate = NONE

        # 4. discard if the response was served from a cache
        if Age header is present:
            candidate = NONE

        # 5. record the candidate if one survived
        if candidate != NONE:
            AttemptSkew = candidate
            ClientSkew  = candidate

A client records the candidate of every response, successful or not. A
``ClientSkew`` that is out of date is replaced by the next response with a
usable ``Date`` header, with no error and no retry. A client updates
``ClientSkew`` even when the operation fails, for example when no retry quota
is left.

For example, a client whose clock is 5 minutes behind the service signs its
first request with its own time. The service rejects it with
``RequestTimeTooSkewed`` and a ``Date`` header 5 minutes ahead of the
midpoint of the round trip. The client sets ``AttemptSkew`` and ``ClientSkew``
to 300 seconds, signs the retry with ``now() + 300 seconds``, and signs the
first request of its next operation the same way.

Retryable errors
================

The error codes that cause a retry for clock skew, and the use of the skew
detection threshold to select them, are specified in the clock skew errors
section of the :ref:`retries page <aws-client-customizations-retries>`. This page
specifies the signing timestamp adjustment applied before that retry. A clock
skew retry consumes retry quota and counts toward the maximum number of
attempts, as the retries page specifies.

Configuration
=============

A client MUST support a setting that turns clock skew correction off. A client
resolves the setting from these sources, from highest precedence to lowest:

#. Client configuration.
#. The environment variable ``AWS_DISABLE_CLOCK_SKEW_CORRECTION=true``.
#. The shared config profile key ``disable_clock_skew_correction=true``.

Clock skew correction is enabled by default.

When correction is disabled, the client:

* MUST NOT apply ``AttemptSkew`` to the signing timestamp.
* MUST NOT update ``ClientSkew`` or ``AttemptSkew`` from response headers.
* MUST NOT treat clock skew error codes as candidates for a retry.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `clock-skew-test-cases.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/clock-skew-test-cases.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/clock-skew-test-cases.schema.json>`__:
  Test cases for clock skew correction. 12 tests.
