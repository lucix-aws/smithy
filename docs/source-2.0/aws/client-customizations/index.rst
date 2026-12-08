.. _aws-client-customizations:

=========================
AWS Client Customizations
=========================

This section is the normative specification of the customizations that AWS
clients apply beyond the Smithy core specification: how they retry requests,
correct for clock skew, describe themselves to services, and handle
credentials during service disruptions. The key words "MUST", "MUST NOT",
"REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",
"MAY", and "OPTIONAL" in these pages are to be interpreted as described in
:rfc:`2119`. The pages use the literal AWS names for environment variables and
configuration files, such as ``AWS_MAX_ATTEMPTS`` and ``~/.aws/config``.

.. toctree::
    :maxdepth: 1

    retries
    retry-header
    clock-skew
    static-stability
    user-agent
    config-files
    defaults-modes
    endpoint-urls
    recursion-detection
    trace-id-propagation
    streaming-operations
