# Setup Instructions for AWS Cognito App
This page is used for developers to learn how to setup and start their own instance of the AWS Cognito Application. This guide is mainly used to setup the `app/messenger` version of the AWS Cognito App but the principals and general understanding of the instructions can be used to build and use other branches of the code.

## Steps Overview
1) Install [Software Dependencies](#software-dependencies)
2) Clone Down [Application Code](#clone-down-application-code)
3) Add [Terraform Config Files](#terraform-config-files)
4) Run [NPM Scripts](#npm-scripts)

---

## Software Dependencies
These are the minimum requirements to run and build the code and infrastructure instructions for the AWS Cognito Application.Be sure to have them installed on your machine.
- Git
- NodeJS 12 or Higher
- NPM 6.14.0 or Higher
- Terraform 1.0.0 or Higher

---

## Clone Down Application Code
Clone the application code to your machine using git through use of the below command within your terminal.
`git clone https://github.com/CRSpradlin/aws-cognito-app.git`

---

## Terraform Config Files
In order to have terraform run successfully, a few files need to be created within the cloned down `aws` folder directory within the code repository. Two of the recommeded files to create in this folder is the `variables.tfvars` file and the `auth.tf` file. Both of these files will automatically be ignored by git via the `.gitignore` file as to prevent developers commiting identifiable AWS account information.

### `variables.tfvars`
Within the `aws` folder, a `variables.tfvars` needs to be created to contain values of terraform variables. Most of the variables have default values so forgetting to assign values for those variables will not stop the terraform building and deploying process. The only mandatory, non-default variable value that needs to be included in the `variables.tfvars` file is the `str_aws_account_id` variable value. This variable does not have a default value and needs to be given one before the terraform plan and build process starts.

Example contents of `aws/variables.tfvars` File:
```hcl
str_aws_account_id = "XXXXXXXXXXXX"
```

There are additional variables which can have their default values overriden. These overriden values can be added to the 'variables.tfvars' file. For a full list of Default Variables who's values can be overriden can be found within the [`aws/variables.tf` file](https://github.com/CRSpradlin/aws-cognito-app/blob/app/messenger/aws/variables.tf).

An example of the `variables.tfvars` file with some overriden values:
```hcl
############ Required Variables
str_aws_account_id = "XXXXXXXXXXXX"

############ Overriden Variables
# Default value "CongitoWebApplication" in auth/variables.tf
str_app_name = "ExampleAppName"

# Default value "use-east-1" in auth/variables.tf
str_region = "us-east-2"

# Default value of 5 in auth/variables.tf
int_dynamo_read_capacity = 10
int_dynamo_write_capacity = 10
```
By providing these values in the `aws/variables.tfvars` file you created, the default values defined in `aws/variables.tf` will be overriden.

#### Additional Configurations
There are a few other variables that can be overridden. These variables do not require a value 

### `auth.tf`

For authentication and connection to your aws account, an `auth.tf` file can be created within the `aws` folder. Further information on how you can authenticate for aws can be found this [Terraform Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs).

Additionally, the auth.tf file can be for gone if you have the aws cli installed with your account information configured.

---

## NPM Scripts
There are a series of scripts to help build and deploy the application.

- `npm run build`: Builds the lambda and lambda-layer code zip files and places them in their respective archive folders.
- `npm run deploy`: Runs the build command and deploys them to the aws infrastructure via Terraform commands.
- `npm test`: Runs Jest and all corresponding `*.test.js` files. Subsequently makes a code coverage report for all `*.js` files.