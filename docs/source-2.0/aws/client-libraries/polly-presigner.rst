.. _aws-client-libraries-polly-presigner:

===================
AWS Polly Presigner
===================

A client provides a utility that generates, without sending, a presigned URL
for a ``GET`` form of the AWS Polly ``SynthesizeSpeech`` operation. A caller
can hand the URL to a mobile device or browser, which sends the request
directly to AWS Polly and receives the audio stream.

The ``SynthesizeSpeech`` operation is modeled as an HTTP ``POST`` that carries
its input in the request body. The presigned form instead carries the input
in the query string of a ``GET`` request.


Inputs and output
=================

The utility requires these inputs:

* Credentials.
* A region name.
* The ``SynthesizeSpeech`` input.

The signing step also takes the number of seconds for which the URL is valid.
The utility returns the presigned URL.

The utility MUST NOT supply a default region.

To compute the presigned URL, the client builds a ``GET`` URL and then signs it.


Building the URL
================

The URL has this form:

.. code-block:: text

    https://{host}/v1/speech?{querystring}

* ``host`` is the AWS Polly endpoint for the region, for example
  ``polly.us-west-2.amazonaws.com``.
* The request path is fixed at ``/v1/speech``. It is the URI of the ``http``
  trait on the ``SynthesizeSpeech`` operation.
* ``querystring`` is built from the ``SynthesizeSpeech`` input as described
  below.

Each input member is serialized to the query string as if it were bound to the
query string with a name equal to the member name. A member that is not set is
omitted. A list member repeats its name once for each value. Values are
percent-encoded, so a space becomes ``%20``.

For this input:

.. list-table::
    :header-rows: 1
    :widths: 40 60

    * - Member
      - Value
    * - ``LexiconNames``
      - ``["mno", "abc"]``
    * - ``OutputFormat``
      - ``"mp3"``
    * - ``SampleRate``
      - ``"128"``
    * - ``Text``
      - ``"Hello World"``
    * - ``TextType``
      - ``"text"``
    * - ``VoiceId``
      - ``"Ewa"``

the query string is:

.. code-block:: text

    LexiconNames=mno&LexiconNames=abc&OutputFormat=mp3&SampleRate=128&Text=Hello%20World&TextType=text&VoiceId=Ewa

With the region ``us-west-2``, the URL is:

.. code-block:: text

    https://polly.us-west-2.amazonaws.com/v1/speech?LexiconNames=mno&LexiconNames=abc&OutputFormat=mp3&SampleRate=128&Text=Hello%20World&TextType=text&VoiceId=Ewa


Signing the URL
===============

The client signs the URL with
`AWS Signature Version 4 query string authentication`_. The request to sign has
these attributes:

.. list-table::
    :header-rows: 1
    :widths: 30 70

    * - Attribute
      - Value
    * - Method
      - ``GET``
    * - URL
      - The URL built above.
    * - Signed headers
      - Only the ``Host`` header.
    * - Body
      - Empty.
    * - Signing name
      - ``polly``
    * - Signing region
      - The region of the request.

With the access key ``akid``, the region ``us-west-2``, a validity of 900
seconds, and the time ``2016-01-01T11:22:33Z``, the query string of the presigned
URL ends with these parameters, after the parameters built above:

.. code-block:: text

    &X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=akid%2F20160101%2Fus-west-2%2Fpolly%2Faws4_request&X-Amz-Date=20160101T112233Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=<signature>


Keeping the serialization current
=================================

If the client serializes the input members by hand instead of generating the
serialization from the model, the serialization has to be updated each time
the ``SynthesizeSpeech`` input gains a member. A client that cannot do this
dynamically SHOULD include an automated test that fails when the input shape
gains a member that the serialization does not handle.

.. _AWS Signature Version 4 query string authentication: https://docs.aws.amazon.com/general/latest/gr/sigv4-add-signature-to-request.html#sigv4-add-signature-querystring
