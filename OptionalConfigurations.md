# Optional Configurations

## Support Email Integration
While the AWS Cognito Application is able to handle a variety of errors and report those errors through the API Gateway responses properly, there are instances of unexpected errors which require additional attention and context. These errors can be sent through a Simple E-Mail Service to email developers of these unexpected errors and exceptions. To configure terraform to build these componets and to have compute infrastructure pieces annouce via email of unexpected errors you can enable this feature. This feature will create a subcomponet within the logging module of any Lambda Function which is created to stream logging events to a subscription filter. The filter is created to identify unhandled exceptions and raise them with any additional context to an email configured by the developer.

To configure and enable this feature, all that needs to be done is to set the variable value of `str_support_email` to the email you wish to have the alerts sent to within the `variables.tfvars` file you created during the [setup process](https://github.com/CRSpradlin/aws-cognito-app/wiki/Setup#variablestfvars).

> Note: At the time of creating the infrastructure, AWS will send an email to the mailing address provided in the variable value. Within 24 hours, you must find the email sent and click the link to start accepting alerts from the AWS Cognito Application. If this email is not confirmed via this method, it may impead the delivery of alerts and may cause additional errors within your application runtime.

## Domain Name Integration
One of the optional configuration variables is a domain name. This will allow you to connect the created api gateway resources to your own domain versus using the default given aws domain/url. The domain is verified by a DNS record. Information on how the verification process works and the steps you need to complete during the verification wait step can be found in this [AWS Documentation Page](https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html).

To enable this optional feature, simply put the domain name you would like your infrastructure to point to as the value to the `str_domain` variable value within your `variables.tfvars` file you created during the [setup process](https://github.com/CRSpradlin/aws-cognito-app/wiki/Setup#variablestfvars).

> Note: DNS Record terraform construction waits until the domain is verified via the DNS method. This can slow the infrastructure application process or may require multiple attempts to apply the infrastructure. This wait process does not occur if you provide an empty string for your domain name as shown in the example `variables.tfvars` file.