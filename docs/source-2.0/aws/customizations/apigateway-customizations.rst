.. _aws-apigateway-customizations:

=================================
Amazon API Gateway Customizations
=================================

.. _aws-apigateway-customizations-services:

Services
========

+-------------+---------------------------------------------------------------------------------------------------------------------------+
| SDK ID      | Service shape ID                                                                                                          |
+=============+===========================================================================================================================+
| API Gateway | `com.amazonaws.apigateway#BackplaneControlService <https://github.com/aws/api-models-aws/tree/main/models/api-gateway>`__ |
+-------------+---------------------------------------------------------------------------------------------------------------------------+

.. region-begin: aws-apigateway-customizations-service-customizations-backfill

.. _aws-apigateway-customizations-accept-header:

Accept header
=============

Customization ID: ``aws.apigateway.acceptJson``

A client for Amazon API Gateway MUST set the ``Accept`` header to the string
literal value of "application/json" for all requests. The ``restJson1`` protocol
does not set an ``Accept`` header.

Protocol test: ``ApiGatewayAccept``.

.. region-end: aws-apigateway-customizations-service-customizations-backfill
