===========================
AWS Route 53 Customizations
===========================

.. _route53-resource-id-prefixes:

--------------------------------
Strip prefixes from resource IDs
--------------------------------

Several AWS Route 53 operations return identifiers that include a path
prefix, for example ``/hostedzone/Z123456789`` for a hosted zone,
``/change/C123456789`` for a change, and ``/delegationset/N123456789`` for a
reusable delegation set. The operations that accept these identifiers expect
only the final segment (``Z123456789``). Clients SHOULD accept the value
exactly as another operation returned it so that output members can be passed
back as input members without editing.

Before serializing a request, a client SHOULD process every input member whose
target shape is named ``ResourceId``, ``DelegationSetId``, or ``ChangeId``. If
the member value contains a ``/``, the client SHOULD replace the value with
the text after the last ``/``. A value that contains no ``/`` is left
unchanged, and an unset member is left unset. This applies to every operation
whose input has such a member, including ``GetChange``, whose ``Id`` member
targets ``ChangeId``. Clients MUST NOT change values in response bodies.

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Value provided by the caller
      - Value serialized into the request
    * - ``/hostedzone/Z123456789``
      - ``Z123456789``
    * - ``/change/C123456789``
      - ``C123456789``
    * - ``Z123456789``
      - ``Z123456789``


.. _route53-invalid-change-batch:

--------------------------------------
``InvalidChangeBatch`` error responses
--------------------------------------

The ``ChangeResourceRecordSets`` operation can return an ``InvalidChangeBatch``
error whose body does not use the standard ``awsRestXml`` error document. The
body's root element is ``InvalidChangeBatch`` itself rather than
``ErrorResponse`` or ``Error``, and it contains a list of messages instead of a
single ``Code`` and ``Message``:

.. code-block:: xml

    <?xml version="1.0" encoding="UTF-8"?>
    <InvalidChangeBatch xmlns="https://route53.amazonaws.com/doc/2013-04-01/">
        <Messages>
            <Message>Tried to create resource record set duplicate.example.com. type A, but it already exists</Message>
        </Messages>
    </InvalidChangeBatch>

A client MUST check the root element of an error response to
``ChangeResourceRecordSets`` before applying the standard ``awsRestXml`` error
parsing. If the root element is named ``InvalidChangeBatch``, the client MUST
return the modeled ``com.amazonaws.route53#InvalidChangeBatch`` error and MUST
populate its ``messages`` member from the ``Message`` elements nested in
``Messages``. If the body has any other root element, the client MUST parse it
as it would any other ``awsRestXml`` error. The ``message`` member of the error
is not present in the document, so a client SHOULD use a fixed description such
as ``ChangeBatch errors occurred``.

If the document contains a ``RequestId`` element, a client SHOULD make its
value available as the request ID of the failed call, because the response
does not carry the request ID in the standard error location.

This customization applies only to ``ChangeResourceRecordSets``.
