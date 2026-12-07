.. _aws-customizations-s3-control:

=============================
AWS S3 Control Customizations
=============================

The S3 Control model and endpoint rule set specify most of the service's
addressing. The rule set puts the ``AccountId`` member in the host as a prefix,
including when a custom endpoint is configured, and rejects values that are not
valid host labels. It selects the FIPS and dual-stack variants, resolves
Outposts access point and bucket ARNs to ``s3-outposts`` endpoints, and returns
the ``x-amz-account-id`` and ``x-amz-outpost-id`` headers for those ARNs. Each
auth scheme that the rule set returns carries the signing name, which is ``s3``
or ``s3-outposts``. The service uses the default
:ref:`restXml error wrapping <restXml-errors>`.


Request signing
===============

S3 Control requests are signed with SigV4 (see :ref:`aws.auth#sigv4-trait`) using
the signing name and the other properties of the auth scheme that endpoint
resolution returns. A client MUST send the ``x-amz-content-sha256`` header on
every request and MUST include it in the signed headers. The value is the
hex-encoded SHA-256 hash of the request payload, which is the hash of an empty
string when the request has no payload.


Request IDs
===========

Every S3 Control response carries the ``X-Amz-Request-Id`` and ``X-Amz-Id-2``
headers. Their values are identical to the ``RequestId`` and ``HostId`` elements
of an error response. A client MUST give customers access to the request ID and
the host ID. A client SHOULD read them from the headers, because the headers are
present in every response and the XML elements only in error responses.
