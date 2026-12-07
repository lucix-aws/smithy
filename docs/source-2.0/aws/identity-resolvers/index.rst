.. _aws-identity-resolvers:

======================
AWS Identity Resolvers
======================

This section specifies the identity resolvers that AWS clients use to obtain
AWS credentials: role assumption, web identity, IAM Identity Center (SSO),
login sessions, the EC2 Instance Metadata Service, S3 Access
Grants, and the default credential provider chain. Resolvers that do not depend
on an AWS service are specified in :ref:`sigv4-identity-resolvers`.

Pages in this section use the literal AWS names for environment variables
(for example ``AWS_ACCESS_KEY_ID``), configuration keys, and files
(``~/.aws/config`` and ``~/.aws/credentials``).

The interactive login flows (SSO login and AWS Sign-In login) are not covered.
Only the session files that those flows produce are documented, on the
:ref:`sso <aws-identity-resolvers-sso>` and
:ref:`login session <aws-identity-resolvers-login>` pages.

.. toctree::
    :maxdepth: 1

    assume-role
    web-identity
    sso
    login-session
    imds
    s3-access-grants
    default-chain
