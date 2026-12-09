.. _aws-client-libraries-cloudfront-signer:

================================
CloudFront URL and Cookie Signer
================================

A client provides utilities that generate signed URLs and signed cookies for
AWS CloudFront private distributions. CloudFront signed URLs and cookies
grant time-limited, policy-controlled access to private content. They are
signed with a CloudFront key pair, not with AWS Signature Version 4. Signing
happens locally and requires neither AWS credentials nor a call to a service.

A client MUST provide utilities that generate:

1. Signed URLs with a canned policy (expiration only).
2. Signed URLs with a custom policy (expiration plus optional restrictions).
3. Signed cookies with a canned policy.
4. Signed cookies with a custom policy.

A client MUST NOT use AWS Signature Version 4 for CloudFront signing.


Inputs
======

Common inputs
-------------

.. list-table::
    :header-rows: 1
    :widths: 20 20 60

    * - Input
      - Type
      - Description
    * - ``resource``
      - string
      - The CloudFront resource the policy applies to. Either an exact URL or
        a URL pattern containing wildcards.
    * - ``keyPairId``
      - string
      - The ID of the CloudFront key pair that corresponds to the private key.
    * - ``privateKey``
      - private key
      - The RSA or ECDSA private key used to sign.
    * - ``expirationDate``
      - timestamp
      - When the signed URL or cookie stops being valid.

A client MUST require all of these inputs.

A client MUST NOT provide a default expiration time. A default could grant
access for longer than the caller intends if the caller forgets to set a
value.

A client SHOULD accept an optional hash algorithm input (``SHA1`` or
``SHA256``). The default is described in :ref:`aws-client-libraries-cloudfront-hash`.
Exposing the hash algorithm as an optional input lets a client add SHA-256
support without breaking existing callers.

Custom policy inputs
--------------------

.. list-table::
    :header-rows: 1
    :widths: 20 20 60

    * - Input
      - Type
      - Description
    * - ``activeDate``
      - timestamp
      - Optional. When the signed URL or cookie becomes valid.
    * - ``ipRange``
      - string
      - Optional. An IPv4 CIDR range that restricts which clients can use the
        signed URL or cookie.

If both ``activeDate`` and ``expirationDate`` are provided, a client MUST
validate that ``activeDate`` is before ``expirationDate``.

A client SHOULD validate that ``ipRange`` is valid IPv4 CIDR notation.
CloudFront does not support IPv6 for IP restrictions.

The resource input
------------------

The ``resource`` input becomes the ``Resource`` field of the policy. It is one
of:

* An exact URL, for example ``https://d111111abcdef8.cloudfront.net/image.jpg``.
* A pattern containing wildcards, for example
  ``https://d111111abcdef8.cloudfront.net/videos/*``.

For a signed URL with an exact resource, the resource is also the base URL to
which the client appends the signing parameters.

For a signed URL with a wildcard resource, the client SHOULD produce the
signing components (``Policy``, ``Signature``, ``Key-Pair-Id``, and
``Hash-Algorithm`` when present) so that the caller can apply them to any URL
that matches the pattern. One signing operation then covers many URLs. To
support this, a client SHOULD expose the individual signing components of a
signing result, and SHOULD provide a way to apply the components to a specific
URL.

For signed cookies, the resource is always the policy ``Resource`` field,
whether it is exact or a wildcard.


Private keys
============

CloudFront supports two key types, and a client MUST support both:

* RSA, using RSASSA-PKCS1-v1_5 (`RFC 3447`_).
* ECDSA on the P-256 curve (also named secp256r1 or prime256v1, `SEC 2`_). A
  client without native elliptic curve support MAY use an additional
  cryptography dependency, but it MUST still support ECDSA.

The client determines the key type from the supplied private key. The caller
does not select it.

A client MUST support loading private keys from PEM (`RFC 7468`_) in these
encodings:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - PEM label
      - Encoding
    * - ``-----BEGIN RSA PRIVATE KEY-----``
      - PKCS#1 (`RFC 8017`_)
    * - ``-----BEGIN PRIVATE KEY-----``
      - PKCS#8 (`RFC 5958`_)
    * - ``-----BEGIN EC PRIVATE KEY-----``
      - SEC1 (`RFC 5915`_)

A client SHOULD also support loading a PEM-encoded key from an in-memory string
or byte array and from a file path.

A client MUST NOT log private key material or include it in error messages or
debug output.


.. _aws-client-libraries-cloudfront-hash:

Hash algorithms
===============

CloudFront verifies signatures with one of two hash algorithms:

* ``SHA1``, the original algorithm.
* ``SHA256``, which has a stronger security posture and is required in
  environments that prohibit SHA-1, such as some FIPS configurations.

The hash algorithm and the key type are independent. CloudFront accepts either
hash with either key type.

A client conveys the hash algorithm to CloudFront with the ``Hash-Algorithm``
query parameter for signed URLs and the ``CloudFront-Hash-Algorithm`` cookie for
signed cookies. When the parameter is absent, CloudFront verifies the signature
with SHA-1 regardless of key type, so signatures created without it remain
valid.

* A client MUST support SHA-256 and SHOULD recommend it to callers.
* A client SHOULD support SHA-1 for compatibility with existing distributions
  and with signed URLs and cookies that were issued earlier. A client that runs
  in an environment that prohibits SHA-1 MAY omit SHA-1 and use SHA-256
  exclusively.
* When the caller does not specify a hash and the client supports SHA-1, the
  client SHOULD default to SHA-1. This matches CloudFront's own default and keeps
  existing output unchanged.
* When the caller does not specify a hash and the client cannot use SHA-1, the
  client MUST default to SHA-256 and MUST emit the hash algorithm parameter.
* A client MAY constrain the combinations of key type and hash that it emits.
  For example, a client can always use SHA-256 for ECDSA keys and reject an
  explicit request for SHA-1 with an ECDSA key. Such a constraint is a choice
  of the client, not a CloudFront restriction.

When signing with SHA-256, a client MUST include ``Hash-Algorithm=SHA256`` in a
signed URL, or ``CloudFront-Hash-Algorithm=SHA256`` in signed cookies.
CloudFront needs the parameter to select the correct hash.

When signing with SHA-1, a client MAY include ``Hash-Algorithm=SHA1`` (or the
equivalent cookie) or omit it. Omitting it leaves SHA-1 output identical to
output created before SHA-256 support existed.

CloudFront does not validate the order of the signing parameters. A client
SHOULD emit them in the order shown in the examples on this page.


Policies
========

CloudFront signs a policy document. A canned policy contains only an expiration
time. A custom policy can add an activation time and an IP restriction.

Canned policy
-------------

The canned policy JSON has this structure:

.. code-block:: json

    {
      "Statement": [
        {
          "Resource": "https://d111111abcdef8.cloudfront.net/image.jpg",
          "Condition": {
            "DateLessThan": {
              "AWS:EpochTime": 1767225600
            }
          }
        }
      ]
    }

A client MUST sign the policy minified, with no whitespace. A client SHOULD emit
the fields in the order shown above so that signatures are deterministic and
can be tested by exact comparison:

.. code-block:: json

    {"Statement":[{"Resource":"https://d111111abcdef8.cloudfront.net/image.jpg","Condition":{"DateLessThan":{"AWS:EpochTime":1767225600}}}]}

The ``Resource`` value MUST match the ``resource`` input exactly. The
``AWS:EpochTime`` value is the expiration time in seconds since the Unix epoch.

A signed URL with a canned policy does not carry the policy. CloudFront
reconstructs the policy from the URL parameters.

Custom policy
-------------

The custom policy JSON has this structure:

.. code-block:: json

    {
      "Statement": [
        {
          "Resource": "https://d111111abcdef8.cloudfront.net/images/*",
          "Condition": {
            "DateLessThan": {
              "AWS:EpochTime": 1767225600
            },
            "DateGreaterThan": {
              "AWS:EpochTime": 1766620800
            },
            "IpAddress": {
              "AWS:SourceIp": "192.0.2.0/24"
            }
          }
        }
      ]
    }

A client MUST sign the policy minified, with no whitespace. A client SHOULD emit
the fields in the order shown above, and within ``Condition`` in this order:

1. ``DateLessThan``, which is always present.
2. ``DateGreaterThan``, when ``activeDate`` is specified.
3. ``IpAddress``, when ``ipRange`` is specified.

A client MUST include ``DateLessThan`` in every custom policy. A client MUST
omit ``DateGreaterThan`` when no activation date is specified, and MUST omit
``IpAddress`` when no IP restriction is specified.

The ``Resource`` field of a custom policy supports two wildcards: ``*`` matches
zero or more characters and ``?`` matches exactly one character. For example,
``https://d111111abcdef8.cloudfront.net/images/*`` grants access to every
object under ``/images/``.

A signed URL or cookie with a custom policy carries the policy, encoded as
described in :ref:`aws-client-libraries-cloudfront-encoding`.

Choosing the policy type
------------------------

A client MUST use a canned policy when the caller provides only
``expirationDate``, with no ``activeDate`` and no ``ipRange``, and the resource
contains no ``*``.

A client MUST use a custom policy when the caller provides any of:

* ``activeDate``
* ``ipRange``
* A ``resource`` that contains ``*``

A wildcard resource requires a custom policy because CloudFront reconstructs a
canned policy from the URL of the actual request, not from the signed
resource. Without the policy document in the URL, the signature does not match.

``?`` is also a CloudFront wildcard, but a client MUST NOT use it to choose the
policy type, because it is ambiguous with the query string delimiter (for
example ``?size=large``).


.. _aws-client-libraries-cloudfront-encoding:

Signature and encoding
======================

To sign, a client computes the signature over the UTF-8 bytes of the minified
policy JSON, using the private key and the selected hash algorithm.

* For RSA keys, the signature is the raw output of RSASSA-PKCS1-v1_5.
* For ECDSA keys, the signature MUST be the DER encoding (`RFC 3279`_) of an
  ASN.1 ``SEQUENCE`` of the two integers ``(r, s)``. CloudFront does not accept
  a raw concatenation of ``r`` and ``s``.

RSA signatures are deterministic: the same policy and key always produce the
same signature. ECDSA signing selects a random nonce for each operation, so the
same policy and key produce a different signature each time, unless the
implementation uses deterministic ECDSA (`RFC 6979`_).

A client MUST encode both the signature and, for a custom policy, the policy
JSON with CloudFront's URL-safe base64 variant. The client first applies
standard base64 encoding (`RFC 4648`_ section 4), then replaces characters:

.. list-table::
    :header-rows: 1
    :widths: 30 30 40

    * - Standard base64
      - CloudFront
      - Note
    * - ``+``
      - ``-``
      - Same as the RFC 4648 URL-safe alphabet.
    * - ``=``
      - ``_``
      - Padding. The RFC 4648 URL-safe alphabet keeps ``=``.
    * - ``/``
      - ``~``
      - The RFC 4648 URL-safe alphabet uses ``_``.

These examples verify an implementation of the encoding:

.. list-table::
    :header-rows: 1
    :widths: 40 30 30

    * - Input bytes
      - Standard base64
      - CloudFront base64
    * - ``[251, 255, 254]``
      - ``+//+``
      - ``-~~-``
    * - ``[251, 255]``
      - ``+/8=``
      - ``-~8_``
    * - ``[61, 43, 47]``
      - ``PSsv``
      - ``PSsv``


Signed URLs
===========

A signed URL with a canned policy has these appended query parameters. The
``Hash-Algorithm`` parameter is required for SHA-256 and optional for SHA-1.

.. code-block:: text

    ?Expires=<epoch-seconds>&Signature=<signature>&Key-Pair-Id=<key-pair-id>[&Hash-Algorithm=SHA256]

A signed URL with a custom policy has these appended query parameters:

.. code-block:: text

    ?Policy=<encoded-policy>&Signature=<signature>&Key-Pair-Id=<key-pair-id>[&Hash-Algorithm=SHA256]

If the resource URL already contains a query string, the client MUST append
the signing parameters with ``&`` instead of ``?``.

``Signature`` and ``Policy`` use the encoding in
:ref:`aws-client-libraries-cloudfront-encoding`.


Signed cookies
==============

For a canned policy, a client MUST return these cookies:

* ``CloudFront-Expires=<epoch-seconds>``
* ``CloudFront-Signature=<signature>``
* ``CloudFront-Key-Pair-Id=<key-pair-id>``
* ``CloudFront-Hash-Algorithm=SHA256``, which is required for SHA-256 and
  optional for SHA-1

For a custom policy, a client MUST return these cookies:

* ``CloudFront-Policy=<encoded-policy>``
* ``CloudFront-Signature=<signature>``
* ``CloudFront-Key-Pair-Id=<key-pair-id>``
* ``CloudFront-Hash-Algorithm=SHA256``, which is required for SHA-256 and
  optional for SHA-1

A client MUST NOT include ``CloudFront-Expires`` for a custom policy.

A client SHOULD return cookie values without a ``Set-Cookie:`` header prefix,
so that the application can add its own attributes such as ``Domain``,
``Path``, ``Secure``, and ``HttpOnly``.


Validation and errors
=====================

A client MUST return a clear error for each of these conditions:

* A required input is missing.
* The private key is not in a supported format.
* The key type is not supported. This covers a valid key whose algorithm
  CloudFront does not accept, such as DSA, and an ECDSA key on a curve other
  than P-256.
* The hash algorithm is not ``SHA1`` or ``SHA256``.
* The resource URL is not valid.
* ``activeDate`` is not before ``expirationDate``.
* The cryptographic signing operation fails.

A client SHOULD provide error messages that help the caller diagnose the
problem.


Policy construction
===================

The ``resource`` and ``ipRange`` inputs are embedded in the policy JSON. A
value that contains a quote, a backslash, or a control character can change the
structure of the policy.

A client MUST prevent caller-supplied values from altering the policy
structure. It does so either by rejecting values that contain ``"``, ``\``, or
control characters, or by escaping them. Rejection is preferred. These
characters are not valid in CloudFront resource URLs or IP ranges, so their
presence indicates unsanitized input.

A client MUST NOT build policy JSON by concatenating or interpolating
caller-supplied values into a JSON string without escaping.

A client MAY accept a complete policy JSON document from the caller. The same
protection applies. The client MUST validate the resource values in the
document and reject unsafe characters.


Packaging and concurrency
=========================

A client SHOULD package the signing utilities separately from the CloudFront
service client, because signing needs no credentials and makes no service
calls. A client MAY ship them in a separate package, in a shared utilities
package, or in the core package, following the packaging conventions of that
client.

A client SHOULD offer separate request types or operations for canned and
custom policies when that improves type safety and discoverability.

Signing utilities MUST be safe to use concurrently, and SHOULD be stateless.


Verifying an implementation
===========================

RSA signatures are deterministic. A client that emits policy JSON in the
field order specified on this page SHOULD verify generated signatures by
comparing them to a known expected value. That one comparison covers the policy
JSON formatting, the signing algorithm, and the CloudFront base64 encoding.

A client that does not control the order of the JSON fields cannot compare to
an expected value. It MUST instead verify cryptographically. ECDSA signatures
are not deterministic, so every client MUST verify them cryptographically:

1. Generate the signed URL or cookie and extract the signature value.
2. Reverse the CloudFront encoding: ``-`` to ``+``, ``_`` to ``=``, ``~`` to ``/``,
   then decode standard base64.
3. Verify the signature over the UTF-8 bytes of the generated policy JSON with the
   public key that corresponds to the private key, using the hash algorithm that
   was selected. For ECDSA, the signature is DER encoded (`RFC 3279`_) and the
   public key is a ``SubjectPublicKeyInfo`` structure (`RFC 5480`_), the
   standard ``-----BEGIN PUBLIC KEY-----`` PEM.

.. _RFC 3279: https://datatracker.ietf.org/doc/html/rfc3279
.. _RFC 3447: https://datatracker.ietf.org/doc/html/rfc3447
.. _RFC 4648: https://datatracker.ietf.org/doc/html/rfc4648
.. _RFC 5480: https://datatracker.ietf.org/doc/html/rfc5480
.. _RFC 5915: https://datatracker.ietf.org/doc/html/rfc5915
.. _RFC 5958: https://datatracker.ietf.org/doc/html/rfc5958
.. _RFC 6979: https://datatracker.ietf.org/doc/html/rfc6979
.. _RFC 7468: https://datatracker.ietf.org/doc/html/rfc7468
.. _RFC 8017: https://datatracker.ietf.org/doc/html/rfc8017
.. _SEC 2: https://www.secg.org/sec2-v2.pdf

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `cloudfront-url-signer-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/tests/cloudfront-url-signer-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/aws/client-libraries/tests/cloudfront-url-signer-tests.schema.json>`__:
  CloudFront URL signing cases. 27 tests.
