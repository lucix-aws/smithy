.. _sigv4-identity-resolvers-refresh:

==================
Credential refresh
==================

Clients cache refreshable credentials, refresh them before they expire, and keep
using the cached credentials when a refresh fails. This page defines the refresh
lifecycle that a caching ``IdentityResolver`` for credentials **MUST** implement:
the cache states, the refresh windows, the rate limit on refresh attempts after
a failure, the concurrency rules, and the invalidation of credentials that a
service rejected.

The lifecycle serves four goals:

* Cache credentials for every in-scope resolver.
* Rate limit calls to the credential source with a jittered backoff when a
  refresh fails.
* Sign requests with cached credentials when a refresh fails, so that the
  service decides whether to accept the request.
* Use the same refresh timing in every client.

Terms
=====

.. list-table::
    :header-rows: 1
    :widths: 28 72

    * - Term
      - Definition
    * - Credential resolver
      - A component that resolves credentials from a source. It is an identity
        resolver for the credentials identity type, a specialization of the
        generic ``IdentityResolver``.
    * - Credential source
      - The service or endpoint that vends credentials to the client, for
        example an HTTP credentials endpoint or a token service.
    * - Refreshable credentials
      - Temporary credentials with an expiration time. The client periodically
        refreshes them from the credential source.
    * - Refresh attempt
      - One attempt to obtain newer credentials from the credential source and
        replace the cached credentials.
    * - Cached credentials
      - The most recently obtained credentials that the client holds. They can
        be valid, expired, or absent if the client has not obtained credentials
        yet.
    * - Advisory refresh window
      - The period before expiration in which the client attempts to refresh
        without blocking the caller where possible. If the refresh fails, the
        client continues with the existing credentials.
    * - Mandatory refresh window
      - The period immediately before expiration in which the client blocks the
        caller to attempt a refresh. If the refresh fails, the client continues
        with the cached credentials.
    * - Refresh backoff
      - The time that the client waits before it attempts another refresh after
        a failure.
    * - Static stability
      - The behavior of continuing to use cached credentials when a refresh
        fails, so that applications keep running through a credential source
        outage.

Scope
=====

The lifecycle applies to every credential resolver that vends refreshable
credentials from a credential source. This includes the
:ref:`HTTP credentials resolver <sigv4-identity-resolvers-http>` and resolvers
that call a token service. A client **MUST** cache credentials for all in-scope
resolvers. Static credential sources, namely environment variables, profile
credentials, and credentials passed in code, are not in scope.

The following resolvers are out of scope. This page does not require a client to
change their caching, refresh timing, or refresh failure behavior:

* The :ref:`process credentials resolver <sigv4-identity-resolvers-process>`.
* Resolvers that users supply.

The client cannot see the credential source or the target service of these
resolvers. They can resolve credentials from systems that reject expired
credentials outright, so continuing to use expired credentials could cause
silent failures in systems outside the client's control. Users who want static
stability for such a resolver can implement it in the resolver itself.

A resolver that manages its own cache and refresh, such as one that resolves
identities for a single bucket or resource, is also out of scope.

A client can let a user configure a resolver for a single operation. That
resolver is short-lived and performs only its initial fetch, so it never reaches
a refresh.

This page does not cover whether the credential source or the target service
accepts credentials that the client considers expired. A client **MUST NOT**
refuse to sign a request only because it considers the credentials expired. If
the credentials are no longer valid, the target service rejects the request and
the client returns that failure. The
`Invalidation on authentication failure`_ section defines how the client
reacts to such rejections.

The page also does not define how an individual resolver fetches credentials.
It defines the refresh lifecycle that wraps those fetches. The resolver that
fetches credentials **SHOULD NOT** implement its own refresh timing or rate
limiting. The caching ``IdentityResolver`` owns the lifecycle, not the
credentials.

Refresh lifecycle
=================

A client **MUST** always cache credentials and **MUST NOT** discard them because
a refresh failed. Once the client has obtained credentials, they stay available
until a successful refresh replaces them. All resilience behavior on this page
depends on this rule.

The lifecycle runs in one of two ways:

On-demand refresh
    The lifecycle runs only when a caller requests credentials, for example when
    signing a request. If no caller needs credentials, the client attempts no
    refresh. The pseudocode on this page describes this model.

Proactive refresh
    A background fetcher runs the lifecycle on its own schedule, independently of
    requests, so that the client obtains newer credentials as soon as they are
    available. See `Proactive refresh`_.

Both models move through the same states and **MUST** follow the requirements
below for failure handling, timing, concurrency, and caching.

At any time the cached credentials are in one of five states:

#. **No credentials.** The client has not obtained credentials yet. This is the
   initial state. If a caller needs credentials, the client **MUST** fetch them
   from the credential source, and all other callers **MUST** block until the
   fetch completes, because there is nothing to return in the meantime. If the
   fetch fails, the client **MUST** raise an error.
#. **Valid credentials.** Cached credentials exist and are not in any refresh
   window. The client uses them without attempting a refresh.
#. **Advisory refresh.** Cached credentials exist and are in the advisory
   refresh window but not in the mandatory refresh window. The client attempts
   to refresh without blocking the caller where possible. If the refresh fails,
   the client **MUST** continue using the existing credentials and **MUST NOT**
   attempt another refresh until the refresh backoff has elapsed.
#. **Mandatory refresh.** Cached credentials exist and are in the mandatory
   refresh window, or they are marked as requiring a refresh before their next
   use. The client **MUST** attempt a refresh and **MUST** block the caller until
   the attempt completes. If the refresh fails, the client **MUST** continue
   using the cached credentials and **MUST NOT** attempt another refresh until
   the refresh backoff has elapsed.
#. **Expired credentials.** Cached credentials exist and are past their
   expiration time. The behavior is the same as for mandatory refresh: the
   client attempts a refresh if the refresh backoff has elapsed, and continues
   using the cached credentials if the refresh fails.

The following pseudocode defines the on-demand lifecycle. The sections after it
state the requirements that the pseudocode does not capture. A client can use
any implementation that behaves the same way.

.. code-block:: text

    GetCredentials():
        # State 1: no credentials yet. Perform the initial fetch.
        if cached_credentials is empty:
            return FetchInitialCredentials()

        # State 2: valid credentials. No refresh needed.
        if not RefreshNeeded():
            return cached_credentials

        # Backoff gate. A previous refresh failed and the refresh backoff has
        # not elapsed. Return cached credentials without calling the source.
        if RefreshRateLimited():
            return cached_credentials

        # State 3: advisory refresh. Does not block the caller.
        if not MandatoryRefreshNeeded():
            return AttemptAdvisoryRefresh()

        # States 4 and 5: mandatory refresh or expired credentials.
        return AttemptMandatoryRefresh()

    FetchInitialCredentials():
        # Blocking: the first caller fetches, the others wait on the lock and
        # reuse the result, so the source is contacted once.
        acquire(refresh_lock)
        try:
            if cached_credentials is not empty:
                return cached_credentials
            if NonRecoverableErrorCached():
                raise cached_error

            new_credentials, error = CallCredentialSource()
            if new_credentials is not empty:
                RecordSuccess(new_credentials)
                return cached_credentials
            if IsNonRecoverableError(error):
                RecordNonRecoverableError(error)
                raise error
            raise NoCredentialsError
        finally:
            release(refresh_lock)

    AttemptAdvisoryRefresh():
        # Non-blocking: if another caller is refreshing, return the cached
        # credentials instead of starting a second refresh.
        if not try_acquire(refresh_lock):
            return cached_credentials
        try:
            return RefreshWhileLocked(RefreshNeeded)
        finally:
            release(refresh_lock)

    AttemptMandatoryRefresh():
        # Blocking: the first caller refreshes, the others wait on the lock
        # and reuse the result.
        acquire(refresh_lock)
        try:
            return RefreshWhileLocked(MandatoryRefreshNeeded)
        finally:
            release(refresh_lock)

    RefreshWhileLocked(still_needed):
        # Another caller may have refreshed or set the backoff while this
        # caller waited for the lock, so check again.
        if not still_needed():
            return cached_credentials
        if NonRecoverableErrorCached():
            raise cached_error
        if RefreshRateLimited():
            return cached_credentials

        new_credentials, error = CallCredentialSource()
        if new_credentials is not empty:
            RecordSuccess(new_credentials)
            return cached_credentials
        if IsNonRecoverableError(error):
            RecordNonRecoverableError(error)
            raise error

        # Refresh failed. Apply the backoff and keep the cached credentials.
        next_refresh_allowed_at = time.now() + RefreshBackoff()
        return cached_credentials

    RecordSuccess(new_credentials):
        cached_credentials = new_credentials
        next_refresh_allowed_at = null
        cached_error = null
        cached_error_expires_at = null

    RecordNonRecoverableError(error):
        cached_error = error
        cached_error_expires_at = time.now() + uniform_random(1s, 5s)

    RefreshNeeded():
        # True in the advisory window, in the mandatory window, and after
        # expiration.
        return WithinAdvisoryWindow() or WithinMandatoryWindow() or Expired()

    MandatoryRefreshNeeded():
        return WithinMandatoryWindow() or Expired()

    RefreshRateLimited():
        return next_refresh_allowed_at != null
            and time.now() < next_refresh_allowed_at

    NonRecoverableErrorCached():
        return cached_error != null and time.now() < cached_error_expires_at

    RefreshBackoff():
        return uniform_random(300 seconds, 600 seconds)

    Invalidate(rejected_identity):
        # Non-blocking: if the lock is held, a refresh or another invalidation
        # is in progress and there is nothing to do.
        if not try_acquire(refresh_lock):
            return
        try:
            # Compare by a stable identifier. A concurrent refresh may have
            # replaced the credentials already, which makes the rejection stale.
            if cached_credentials is not empty
                    and cached_credentials.AccessKeyId == rejected_identity.AccessKeyId:
                cached_credentials.Expiration = time.now()
        finally:
            release(refresh_lock)

Initial fetch
-------------

If the initial fetch fails, the client raises the error from the credential
source when that error is non-recoverable. Otherwise it raises an error that
reports that no credentials were available, because there are no cached
credentials to fall back on.

Advisory and mandatory refresh
------------------------------

Advisory refresh does not block the caller, so only the caller that acquires the
lock contacts the credential source. Other callers return the cached credentials
immediately.

On a successful refresh, the client replaces the cached credentials and clears
the refresh backoff. On a non-recoverable error, the client raises immediately,
even in the advisory window where the cached credentials are still valid,
because further attempts cannot succeed without user action. Raising the error
in the advisory window gives the user time to act before the credentials expire.
On any other failure, the client applies the refresh backoff and returns the
cached credentials.

Mandatory refresh blocks the caller. The first caller to acquire the lock
contacts the credential source, and the other callers wait on the lock and reuse
the result. Success and failure handling are identical to advisory refresh.

Calling the credential source
-----------------------------

``CallCredentialSource`` calls the credential source, including whatever retries
the resolver's underlying client performs. It returns new credentials on
success and an empty result on failure. Any outcome that does not produce valid
fresh credentials is a failure, whatever the underlying error.

A response that carries credentials whose ``Expiration`` is at or before
``time.now()`` **MUST** be treated as a failed refresh. The client retains the
previously cached credentials, does not replace them with the expired response,
and applies the refresh backoff. This case occurs when a credential source is
reachable but no longer produces fresh credentials, for example when it keeps
serving the last credentials that it received.

A failed call **MUST NOT** discard or invalidate the cached credentials. The
client **MUST** keep the credentials that it had before the failed attempt.

Non-recoverable errors
----------------------

A non-recoverable error is a failure for which the resolver knows that retrying
the refresh cannot succeed without external action. A resolver **MAY** signal
that a refresh failure is non-recoverable. Resolver specifications list the
errors that they treat as non-recoverable, for example a cached login token that
has expired or a token service that rejects the identity token that the client
sent. Resolvers reserve this signal for cases where they have positive
knowledge that retrying is futile.

When the caching ``IdentityResolver`` receives a non-recoverable error on the
on-demand path, it **MUST NOT** apply the refresh backoff and **MUST** raise the
error to the caller immediately. This lets a resolver report actionable errors,
such as an instruction to sign in again, without the five to ten minute delay of
the refresh backoff.

A proactive refresh has no caller to raise to. In that case the fetcher
**MUST NOT** apply the refresh backoff, so that the next on-demand resolution
attempts the refresh again and raises the error to its caller.

The client can detect a non-recoverable error before it contacts the credential
source, or the credential source can return it during an initial fetch or a
refresh. Both kinds differ from an authentication failure that a target service
returns for a request signed with cached credentials. Those failures follow the
`Invalidate`_ path and the refresh lifecycle does not raise them.

To protect the credential source from a caller that requests credentials
repeatedly after a non-recoverable error, for example an application that
catches the error and retries in a loop, the client **MUST** cache the error for
a short, jittered period and re-raise the cached error to subsequent callers
without repeating the fetch or refresh. This applies to every non-recoverable
error, whether the client detects it before contacting the source or the source
returns it.

When an attempt fails with a non-recoverable error, the client **MUST** set
``cached_error`` to that error and ``cached_error_expires_at`` to
``time.now()`` plus a uniformly random duration between 1 and 5 seconds. The
first caller receives the error immediately. Subsequent callers receive the
cached error until the duration elapses. The client checks
``NonRecoverableErrorCached`` after it acquires the refresh lock and before it
contacts the credential source.

When the duration elapses, the next request resolves credentials again. If the
user has fixed the cause, the attempt succeeds and credentials recover without a
separate detection mechanism. A successful fetch or refresh **MUST** clear the
cached error.

Invalidate
----------

``Invalidate()`` marks the credentials that the caching ``IdentityResolver``
holds for refresh. The client calls it when a target service rejects
credentials with an authentication failure. See
`Invalidation on authentication failure`_.

When ``Invalidate()`` is called on the caching ``IdentityResolver``, it **MUST**
set the ``Expiration`` of the cached credentials to ``time.now()``, but only if
the resolver still holds the identity that signed the rejected request. The
caller passes the rejected identity, and the resolver compares a stable
identifier of that identity with the one of its cached identity. For access key
credentials the identifier is the access key ID.

If the identifiers match, setting ``Expiration`` to ``time.now()`` routes the
next call to ``GetCredentials()`` through the mandatory refresh path. If they do
not match, a concurrent refresh already replaced the credentials and the
rejection is stale, so the resolver **MUST** leave the cached credentials
unchanged.

``Invalidate()`` **MUST NOT** discard the cached credentials and **MUST NOT**
clear or bypass the refresh backoff.

If a previous refresh failed and the refresh backoff has not elapsed when
``Invalidate()`` is called, the next call to ``GetCredentials()`` returns the
cached credentials and does not contact the credential source. The client
attempts a new refresh only after the backoff elapses. This keeps static
stability during a credential source outage and ensures that repeated service
rejections do not produce repeated calls to the credential source.

If the mandatory refresh succeeds, later requests are signed with the new
credentials. This is the common case when the credential source is healthy but
an underlying session was rotated or revoked. If the mandatory refresh fails,
the client continues with the cached credentials as described on this page.

Refresh backoff
---------------

``RefreshBackoff`` returns the time that the client waits before it attempts
another refresh after a failure. The client **MUST** use a uniformly random
duration between 5 and 10 minutes (300 to 600 seconds).

After a failed refresh, the client **MUST** set ``next_refresh_allowed_at`` to
``time.now() + RefreshBackoff()``. Later calls to ``GetCredentials()`` check it
through ``RefreshRateLimited()`` and skip the credential source until
``next_refresh_allowed_at`` is reached.

The client **MUST NOT** limit the number of refresh cycles. It keeps attempting
refreshes until one succeeds.

Proactive refresh
-----------------

A proactive fetcher runs the lifecycle on a background schedule instead of
waiting for a ``GetCredentials()`` call. Because it runs in the background, it
**MUST NOT** block the caller. Requests keep using the cached credentials while
a refresh is in progress.

A client **SHOULD** consider a proactive fetcher when its language supports
background work and when holding the freshest possible credentials improves
durability. This helps most with credential sources that can publish newer
credentials well before the current ones expire. Consider credentials with a
six-hour lifetime and a source outage that begins shortly before expiration. An
on-demand client that refreshes only in the advisory window has a narrow period
to recover before the credentials expire. A fetcher that has been refreshing
throughout the lifetime is more likely to hold credentials with enough remaining
lifetime to get through the outage.

A proactive fetcher **MAY** look for newer credentials at any time, including
before the advisory window opens. This earlier timing is the only way in which
it differs from the on-demand lifecycle. In every other respect it **MUST**
meet the same requirements:

* **Caching.** The fetcher caches credentials, and a failed refresh **MUST NOT**
  discard or invalidate them.
* **Rate limiting.** After a recoverable refresh failure, the fetcher **MUST**
  apply the jittered refresh backoff before it contacts the credential source
  again. A non-recoverable error **MUST NOT** set the refresh backoff, so that
  the next on-demand refresh can raise it to a caller.
* **Use of cached credentials on failure.** When a background refresh fails, the
  client **MUST** keep the cached credentials and continue using them for
  requests. The next on-demand refresh raises a non-recoverable error, because a
  caller is available then.

Refresh behavior
================

When a refresh attempt fails, the client **MUST** keep signing requests with the
cached credentials, even if they are past their ``Expiration``, instead of
raising an error or discarding them. The service decides whether to accept or
reject the request. The client **MUST** also rate limit later refresh attempts
with the backoff defined above, to reduce the load on the credential source
during an outage.

This avoids client-side outages when a credential source is temporarily
unavailable. The client keeps operating with the most recently obtained
credentials while it periodically retries the source.

A client that uses identity resolvers **MUST** implement this behavior in the
``IdentityResolver`` that caches resolved identities and manages the refresh
lifecycle. The behavior **MUST** apply to all in-scope credential sources
consistently and **MUST NOT** be reimplemented by each resolver.

A client that predates identity resolvers **SHOULD** implement the behavior in
its shared credential caching layer. A client that cannot restructure its
credential classes without breaking compatibility **MAY** implement the behavior
in each resolver, but **MUST** keep the behavior consistent across all in-scope
resolvers.

A client that extended the ``Expiration`` of cached credentials to defer the next
refresh **SHOULD** track the retry interval through the refresh backoff instead,
and not extend ``Expiration`` beyond the actual expiry of the credentials.

Failed refresh messaging
------------------------

When the client applies the refresh backoff after a failed refresh, it **MUST**
log a message that includes the error from the credential source and tells the
user when the next refresh will be attempted. The recommended wording is:

    Credential refresh failed: ``<error from credential source>``. The client
    will continue using cached credentials. A refresh of these credentials will
    be attempted again after ``<n>`` seconds.

Here ``<n>`` is the number of seconds until ``next_refresh_allowed_at``.

Refresh timing
==============

The on-demand ``GetCredentials()`` path uses two refresh windows based on
expiration: an advisory window and a mandatory window. A client **MUST**
implement both.

The advisory window defines when the client begins to refresh based on
expiration. It does not stop a client from looking for newer credentials earlier
through a proactive fetcher.

The client does not need to offer user configuration for the windows. If a
client already lets users configure the advisory window or the mandatory window
and a user set a value, the client **MUST** use the configured value instead of
computing the window as described below. A client that does not support
configuring a window **MUST** compute it as described below. A client that
supports configuring both windows **MUST** reject as invalid any configuration
in which the mandatory window is longer than the advisory window.

Advisory refresh window
-----------------------

The advisory window is the outer window. When credentials enter it, the client
attempts to refresh without blocking the caller where possible. If the attempt
fails, the client **MUST** continue using the existing credentials and
**MUST NOT** attempt another refresh until the refresh backoff has elapsed.

When no advisory window is configured, the client **MUST** compute the
effective window from the lifetime of the credentials it received. After it
obtains credentials, the client **MUST** compute the lifetime as ``Expiration``
minus the current time, and select the window from the following table:

.. list-table::
    :header-rows: 1
    :widths: 50 50

    * - Credential lifetime
      - Advisory refresh window
    * - 20 minutes or less
      - 5 minutes
    * - More than 20 minutes and less than 90 minutes
      - 15 minutes
    * - 90 minutes or more
      - 60 minutes

The effective window stays fixed for a set of credentials until the client
obtains a new set with a successful refresh. If an advisory refresh attempt
fails, the client **MUST NOT** recompute the window for the same credentials.
It **MUST** defer the next attempt according to the refresh backoff. When a
later attempt succeeds and returns a new set of credentials, the client
**MUST** compute a new effective window for them.

Mandatory refresh window
------------------------

The mandatory window is the inner window, closer to expiration. When credentials
enter it, the client **MUST** block the caller until the refresh attempt
completes. If the refresh fails, the client **MUST** continue using the existing
credentials and **MUST NOT** attempt another refresh until the refresh backoff
has elapsed.

The mandatory window **SHOULD** be 1 minute before expiration. It **MUST NOT**
be longer than the advisory window.

If the lifetime of the credentials is shorter than the mandatory window, the
client resolves credentials on each call. A client does not need to shorten the
mandatory window for this case.

Credentials can also enter the mandatory refresh path before expiration when
they are invalidated after a target service rejected them. See
`Invalidation on authentication failure`_.

The two windows prevent a race in which credentials returned by a non-blocking
refresh expire before the request completes. The mandatory window makes the
client block before the credentials are too close to expiry.

Concurrency
===========

One lock coordinates all access to ``cached_credentials``, so that only one
caller contacts the credential source at a time and concurrent operations cannot
interfere with each other. A refresh that another caller is performing is *in
flight*.

When several requests need credentials at the same time, the client **MUST**
ensure that only one refresh attempt is in flight. The client **MUST NOT** let
several callers each start their own refresh, so that a burst of concurrent
callers cannot overwhelm the credential source when cached credentials need a
refresh.

What the other callers do depends on the state of the credentials:

Advisory refresh
    One caller performs the refresh. Other callers **SHOULD** return immediately
    with the existing cached credentials instead of waiting. A client that
    cannot return cached credentials to other callers during a refresh, for
    example because of its architecture, **MAY** block all callers until the
    refresh completes, but **MUST** return the existing credentials if the
    refresh fails.

Mandatory refresh or expired credentials
    One caller performs the refresh. All other callers **MUST** wait for the
    in-flight refresh to complete and reuse its result.

The pseudocode above shows the locking pattern that a client **SHOULD** use. It
uses two lock operations. ``try_acquire`` returns immediately with a boolean that
says whether the lock was obtained. ``acquire`` blocks until the lock is
obtained. Advisory refresh uses ``try_acquire`` so that a caller never waits.
Mandatory refresh uses ``acquire`` so that callers block and reuse the in-flight
result. In both cases the caller checks the state of the credentials again after
it acquires the lock, so that it does not refresh credentials that another
caller just replaced. Implementations **MAY** use any equivalent mechanism that
achieves the same behavior.

``Invalidate()`` also changes ``cached_credentials`` and **MUST** use the same
lock. It compares the stable identifier of the rejected identity with the cached
credentials and then conditionally sets ``Expiration``. This compare-and-set
**MUST** be atomic, so that a concurrent refresh cannot replace the credentials
between the comparison and the change. Clients **SHOULD** use the refresh lock
that already guards ``cached_credentials``.

Invalidation on authentication failure
======================================

Credentials can become invalid before they expire. An external action, such as
revoking a session or deleting a role, can make a target service reject
credentials that the client still considers valid. The client has no
expiration-based signal that a refresh is needed, so without intervention it
keeps signing with the rejected credentials until they expire.

To handle this, the client invalidates its cached credentials when a target
service reports that they are no longer valid. Invalidation marks the cached
credentials for refresh so that the next call obtains new credentials, and it
keeps the static stability and rate limiting behavior defined on this page.

Trigger
-------

When a target service rejects a request with an authentication error that says
the credentials are no longer valid, the client **MUST** call ``Invalidate()`` on
the ``IdentityResolver`` that produced the credentials. AWS clients treat the
error codes ``ExpiredToken`` and ``InvalidToken`` as such authentication
failures.

The client **MUST NOT** treat a generic authorization error such as
``AccessDenied`` as a trigger. An authorization error means that the credentials
are valid but lack permission for the operation. Refreshing them produces
credentials with the same permissions and cannot fix the failure.

Behavior
--------

``Invalidate()`` routes the next ``GetCredentials()`` call through the mandatory
refresh path. See `Invalidate`_ for its full behavior, including its interaction
with the refresh backoff. Invalidation does not discard the cached credentials
and does not bypass the refresh backoff, so a credential source outage cannot
turn a flood of service rejections into a flood of refresh attempts.

The client retries the request that received the rejection according to its
retry behavior, which classifies these authentication failures as retryable.
Because invalidation routes the next credential resolution through the
mandatory refresh path, a retry attempt that resolves the identity again gets
the refreshed credentials. If the refresh backoff is active when the rejection
arrives, the retry attempt receives the same cached credentials.

Matching the failed credentials
-------------------------------

A concurrent refresh can replace the cached credentials between the time a
request is signed and the time its rejection arrives. Invalidating in that case
would mark valid, new credentials for an unnecessary refresh.

To prevent this, the caching ``IdentityResolver`` **MUST** invalidate only when
the credentials that signed the rejected request are still the credentials that
it holds, compared by a stable identifier. The client passes the rejected
identity to ``Invalidate()``, and the resolver invalidates only on a match. For
access key credentials the identifier is the access key ID.

Because invalidation does not discard the cached credentials, the comparison
prevents a redundant refresh and does not preserve credential availability.
Invalidating credentials that a concurrent refresh already replaced would only
cause an extra refresh attempt, still subject to the refresh backoff.

Detection
---------

A client **MUST** detect authentication failures from target services and call
``Invalidate()`` in response. A client that follows the interceptor model
**SHOULD** do this with an interceptor that inspects the response after a failed
attempt and calls ``Invalidate()``. A client without interceptors **MAY** use an
equivalent request pipeline mechanism.

Retries within a refresh attempt
================================

The lifecycle defines the behavior between refresh attempts, the refresh cycle.
It does not define the retries within one attempt. The client treats the whole
attempt, including any retries that the underlying client or resolver performs,
as one unit:

* If the unit succeeds, the refresh attempt succeeded.
* If the unit fails, because all retries were exhausted or the error cannot be
  retried, the refresh attempt failed and the refresh backoff applies.

A resolver specification **MAY** define extra retry behavior within an attempt,
for example retrying with a reloaded identity token after the token service
reports that the token expired. A client **MUST** complete that behavior before
it considers the refresh attempt failed.

Credential caching
==================

A client **MUST** cache credentials in memory for all in-scope resolvers, to
reduce calls to credential sources and improve performance. Once the client
obtains credentials, they stay available until a successful refresh replaces
them. A failed refresh **MUST NOT** discard or invalidate cached credentials.
This applies to every in-scope resolver instance, including instances that a
user creates directly and instances that are not part of the default chain,
because caching belongs to the resolver and not to the chain that contains it.

The refresh lifecycle (advisory refresh, mandatory refresh, backoff on failure)
governs when the client refreshes cached credentials.

Sharing the default resolver
----------------------------

A client **SHOULD** let a single default credential resolver instance be shared
by all clients in a process that use the default resolver chain, for example
through a session object, or by injecting the same instance into each client.
When the instance is shared, the refresh lifecycle applies once to the shared
instance and not independently for each client. The concurrency requirements
above already account for several callers using one resolver. A client
**SHOULD NOT** implement the sharing with a process-wide global singleton.

Sharing avoids redundant calls to credential sources and avoids parsing the
configuration and credentials files again for each client. It matters most for
resolvers where every independent resolution makes a new call to a token
service, because an application that creates many clients can otherwise
generate enough traffic to be throttled.

A client with a shared session or per-process state **SHOULD** cache credentials
there and not per client.

Test cases
==========

The behavior in this page is checked by this test suite. Each suite is a JSON file with a JSON Schema that defines it. Each test has an ``id`` and a ``documentation`` sentence.

* `credential-refresh-tests.json
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/credential-refresh-tests.json>`__
  and its `schema
  <https://github.com/smithy-lang/smithy/blob/main/docs/source-2.0/additional-specs/identity-resolvers/tests/credential-refresh-tests.schema.json>`__:
  Credential refresh cases. 26 tests.
