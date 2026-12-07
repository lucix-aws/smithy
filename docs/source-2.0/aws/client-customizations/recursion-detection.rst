.. _aws-client-customizations-recursion-detection:

===================
Recursion detection
===================

A client running in AWS Lambda forwards the invocation's X-Ray trace ID in the
``X-Amzn-Trace-Id`` request header. The trace ID carries a "lineage" that
records what originated the invocation, for example a write to a specific S3
bucket. Services use the lineage to detect an invocation loop, such as a
function that writes back to the bucket that triggers it, and to stop it. The
client only passes the value along. It does not interpret it.


Reading the trace ID
====================

Within a Lambda environment, the lineage is user data embedded in the X-Ray
trace ID. Lambda provides the trace ID in the ``_X_AMZN_TRACE_ID`` environment
variable. When a client constructs a request, it MUST first determine whether
the request already has an ``X-Amzn-Trace-Id`` header. If the header is not set,
the client MUST read the ``AWS_LAMBDA_FUNCTION_NAME`` and ``_X_AMZN_TRACE_ID``
environment variables. If ``AWS_LAMBDA_FUNCTION_NAME`` has a value and
``_X_AMZN_TRACE_ID`` is set, the client MUST add an ``X-Amzn-Trace-Id`` header
with the value of ``_X_AMZN_TRACE_ID``.

Lambda environments that run more than one invocation at a time in a single
process do not provide a per-invocation value in the environment variable. See
:ref:`aws-client-customizations-trace-id` for how a client obtains the trace ID in
those environments.

The following sources of an ``X-Amzn-Trace-Id`` value MUST take priority over
the ``_X_AMZN_TRACE_ID`` environment variable:

* A field modeled to be sent as the ``X-Amzn-Trace-Id`` header, if the customer
  provided a value for the field.
* A custom ``X-Amzn-Trace-Id`` header that the customer set on the request.
* A service customization that adds ``X-Amzn-Trace-Id`` to the request.

.. code-block:: text

    # AWS_LAMBDA_FUNCTION_NAME=some-function
    # _X_AMZN_TRACE_ID=Root=1-5759e988-bd862e3fe1be46a994272793;Parent=53995c3f42cd8ad8;Sampled=1;lineage=a87bd80c:0,68fd508a:5,c512fbe3:2

    X-Amzn-Trace-Id: Root=1-5759e988-bd862e3fe1be46a994272793;Parent=53995c3f42cd8ad8;Sampled=1;lineage=a87bd80c:0,68fd508a:5,c512fbe3:2

If ``AWS_LAMBDA_FUNCTION_NAME`` is not set, the client MUST NOT send the header
from ``_X_AMZN_TRACE_ID``, even when that variable is set. If the request
already has an ``X-Amzn-Trace-Id`` header, the client MUST keep its value and
ignore the environment variable.


Header value safety
===================

The value of ``_X_AMZN_TRACE_ID`` contains only non-control ASCII characters.
The variable is an environment variable and can be controlled by user input, so
a client MUST NOT insert the value into an HTTP request unless it first
validates that the value is a legal HTTP header value or percent-encodes it.
`RFC 9110 section 5.5`_ defines legal header field values, and
`RFC 3986 section 2.1`_ defines percent-encoding.

A client that percent-encodes the value MUST encode the characters in the hex
range ``0x00`` to ``0x1F``. It MUST NOT encode alphanumeric characters or any of
the characters ``-``, ``=``, ``;``, ``:``, ``+``, ``&``, ``[``, ``]``, ``{``,
``}``, ``"``, ``'`` and ``,``. Services do not expect percent-encoding in a
trace ID, so the character set keeps every character that a trace ID normally
contains. The purpose is only to keep characters that would break the HTTP
request out of the header value.

A client that validates the value rather than encoding it MUST fail the request
with a validation error when the value is not a legal header value.

.. code-block:: text

    # _X_AMZN_TRACE_ID contains a control character (line feed)
    _X_AMZN_TRACE_ID="first\nsecond"

    # A client that percent-encodes sends:
    X-Amzn-Trace-Id: first%0Asecond

    # A client that validates fails the request with a validation error.

    # _X_AMZN_TRACE_ID contains characters that stay as they are
    _X_AMZN_TRACE_ID="test123-=;:+&[]{}\"'"
    X-Amzn-Trace-Id: test123-=;:+&[]{}"'


.. _RFC 9110 section 5.5: https://www.rfc-editor.org/rfc/rfc9110#section-5.5
.. _RFC 3986 section 2.1: https://datatracker.ietf.org/doc/html/rfc3986#section-2.1
