.. _aws-machinelearning-customizations:

======================================
Amazon Machine Learning Customizations
======================================

.. _aws-machinelearning-customizations-services:

Services
========

+------------------+-------------------------------------------------------------------------------------------------------------------------------+
| SDK ID           | Service shape ID                                                                                                              |
+==================+===============================================================================================================================+
| Machine Learning | `com.amazonaws.machinelearning#AmazonML_20141212 <https://github.com/aws/api-models-aws/tree/main/models/machine-learning>`__ |
+------------------+-------------------------------------------------------------------------------------------------------------------------------+

.. region-begin: aws-machinelearning-customizations-service-customizations-backfill

.. _aws-machinelearning-customizations-set-host-to-value-of-predictendpoint:

Set host to value of PredictEndpoint
====================================

Customization ID: ``aws.machinelearning.predictEndpoint``

The `Predict
operation <https://docs.aws.amazon.com/machine-learning/latest/APIReference/API_Predict.html>`__
makes use of an endpoint provided by other operations in the service. The
operation expects that the request will be sent to the host specified in the
``PredictEndpoint`` parameter. An AWS client SHOULD automatically set the host
for the request to the host from the ``PredictEndpoint`` value. Without this
customization, the request goes to the endpoint that the client resolves for the
service, and ``PredictEndpoint`` is only serialized into the body.

Protocol test: ``MachinelearningPredictEndpoint``.

.. region-end: aws-machinelearning-customizations-service-customizations-backfill
