.. _aws-client-customizations-trace-id:

======================================================
X-Ray trace ID propagation in multi-concurrency Lambda
======================================================

A client running in AWS Lambda attaches the invocation's X-Ray trace ID to
every request in the ``X-Amzn-Trace-Id`` header (see
:ref:`aws-client-customizations-recursion-detection`). The client normally reads the
trace ID from the ``_X_AMZN_TRACE_ID`` environment variable. A Lambda
environment that runs several invocations at the same time in one process
cannot represent them with one process-wide variable. In such an environment,
the Lambda runtime stores the trace ID of each invocation in a per-invocation
context, and the client reads the trace ID from that context first.

A client can check the ``AWS_LAMBDA_MAX_CONCURRENCY`` environment variable to
determine whether the environment is multi-concurrent.


Resolving the trace ID
======================

A client that runs in a language with a per-invocation context mechanism MUST
resolve the trace ID in this order:

1. The trace ID in the per-invocation context for the current invocation.
2. The value of the ``_X_AMZN_TRACE_ID`` environment variable.

If the context holds no value, the client MUST fall back to the environment
variable, so that environments with one invocation at a time and runtimes that
do not populate the context keep working.

The ``AWS_LAMBDA_FUNCTION_NAME`` condition, the precedence of an
``X-Amzn-Trace-Id`` header that is already set, and the header value safety
rules in :ref:`aws-client-customizations-recursion-detection` apply to the resolved
value in the same way as to the environment variable.

A client in a language where each invocation runs in its own process needs no
per-invocation context. The Lambda runtime sets ``_X_AMZN_TRACE_ID`` in the
environment of the process that handles an invocation, so each process reads
its own trace ID.


Per-invocation context
======================

How a client reads the per-invocation context depends on the concurrency model
of the language.

Thread-based concurrency
    The Lambda runtime stores the trace ID in storage that child threads
    inherit, before it calls the customer's handler. The client reads the value
    from that storage when it sends a request and adds it to the header.

    A request can run on a thread other than the one that called the client,
    for example a retry or a chained future. Before the client dispatches the
    work, it MUST capture the trace ID, and it MUST set the trace ID in the
    context of the executing thread before it sends the request. This works for
    threads that exist before the invocation starts and do not inherit the
    context.

    Trace ID propagation is undefined when customer code, rather than the
    client, runs a call on a thread that was created before the runtime stored
    the trace ID, such as a thread of a shared pool created at process
    startup, and when customer code runs a call on a virtual thread. Child
    threads that customer code creates directly inherit the trace ID.

    Threads return to a pool after an invocation completes. The Lambda runtime
    MUST clear the stored trace ID after each invocation so that later
    invocations do not see a stale value.

Asynchronous context storage
    In a runtime with an event loop, the Lambda runtime and the client use a
    shared library to store the trace ID in storage that follows the current
    asynchronous execution context. The runtime sets the trace ID before it
    calls the customer's handler. The client reads the trace ID from the same
    storage. The value is visible in all nested asynchronous operations of the
    handler, such as promises, callbacks and timers. Concurrent invocations run
    in separate contexts and do not see each other's trace ID.

    The runtime and the client can load separate copies of the shared library.
    The library therefore registers its singleton instance in a process-wide
    global registry and reuses an existing instance, so that all copies use the
    same storage.


Error handling
==============

A client MUST NOT throw an exception when it fails to retrieve the trace ID
from the per-invocation context. The client MUST behave as follows:

1. The client MUST try the per-invocation context first. If the value is null,
   undefined or unavailable, the client MUST silently fall back to the
   ``_X_AMZN_TRACE_ID`` environment variable.
2. If the context and the environment variable are both null or empty, the
   client MUST omit the ``X-Amzn-Trace-Id`` header from the request. The client
   MUST NOT raise an error or log a warning.
3. The client MUST treat a null value (or the language's equivalent, such as an
   undefined value returned outside an active context) as "not present" and
   continue with the next source. The Lambda runtime MUST NOT store a null
   value in the context. It stores a valid trace ID or stores nothing.
4. If reading the per-invocation context throws an unexpected exception, for
   example because the library that provides the context is not available, the
   client MUST catch the exception, silently fall back to the environment
   variable, and MUST NOT propagate the error to the customer.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `trace-id-propagation-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/trace-id-propagation-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-customizations/tests/trace-id-propagation-tests.schema.json>`__:
  Cases for resolving the X-Ray trace ID from the per-invocation context and the
  _X_AMZN_TRACE_ID environment variable in AWS Lambda. 12 tests.
