# Infrastructure
The AWS Cognito Application is an application built and ran within the Amazon Web Services Cloud Service Platform. To minimize running and maintenance costs, infrastructure is written as code alongside computational logic code ran on the defined infrastructure through use of Terraform. 

Below is a graphical overview of the AWS Cognito Application within its `app/messenger` form:
> Click on the image to navigate to an interactive version of the architecture diagram.
 
[![MessengerAppDiagram](https://github.com/CRSpradlin/aws-cognito-app/wiki/media/images/MessengerAppDiagram.drawio.png)](https://crspradlin.github.io/aws-cognito-app/)

The main infrastructure componets are as follows:

- ### Lambda
- ### Dynamo DB
- ### API Gateway
- ### Simple Email Service (SES)

## Lambda
This is the brain of the AWS Cognito Application. Lambda functions are used to execute code instructions to manipulate different other AWS components to store, update and remove user data from Dynamo Tables, return responses to API Gateway, etc. All Lambda functions within the AWS Cognito Appliction run NodeJS and all code ran on the infrastructure is 100% covered through unit tests. To learn more about Lambda visit the [AWS Lambda Homepage](https://aws.amazon.com/lambda/).

## Dynamo DB
This is the storage for the AWS Cognito Application. Dynamo Tables are used to organize and store information pertaining to users and their data. To learn more about Dynamo DB visit the [AWS Dynamo Homepage](https://aws.amazon.com/dynamodb/).

## API Gateway
This is the user interface for the AWS Cognito Appliction. API Gatway allows AWS Cognito Appliction to expose REST endpoints to allow a variety of front-end applications to interface with the user data and computational capability of the AWS infrastructure. CORs policies can be enforced to lock-down access to only your front-end applications.

API Gateway also hosts the web-socket infrastructure of the AWS Cognito Application to send real-time messages back to users.

To learn more about API Gateway, visit the [AWS API Gateway Homepage](https://aws.amazon.com/api-gateway/)

## Simple Email Service
This is the alert mechanism for the AWS Cognito Application
