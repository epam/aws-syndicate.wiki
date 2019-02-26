### 2.1 Pre-Requisites

To successfully setup and use the Syndicate, you need the following software to be installed:

```
 Python 2.
 pip 9.0+
 Apache Maven 3.3.
```
To begin, please clone the Syndicate repository from Github.

Please note: you can find example contents of the files described in the document in this folder.

### 2.2 Installing the Framework

1. Run the following command in the Syndicate repository root folder to install the framework:
    pip install.
2. Set up the Syndicate Java plugin
    mvn install
3. Set up the sdct.conf deployment configuration file, as described in the section below.


### 2.3 Deployment Configuration File (sdct.conf)

The sdct.cong file includes the deployment configuration needed for the Syndicate to perform on your
AWS account.

```
The path to the folder with the sdct.conf file should be specified in the
SDCT_CONF environment variable.
```
You can find the example file in the AWS Syndicate GitHub repository.

#### 2.3.1 Parameters List

The configuration is described in the following set of parameters (the required ones are marked with an
asterisk *):

```
 project_path* – the path to the project folder containing files with the .json descriptions of AWS
resources to be deployed.
 account_id* – the ID of the account where you want to deploy AWS resources.
 aws_access_key_id* – AWS access key ID to be used to deploy AWS resources.
 aws_secret_access_key* – AWS secret access key to be used to deploy AWS resources.
 access_role – an existing IAM role in the AWS account to be used during deployment. If the role
is specified, deployment framework will assume it for further usage. If the access role it is not
specified – the user whose access key and secret key are given, should have permissions to deploy
resources.
 region* – the region to deploy resources. Use native AWS names. For example, ‘eu-central-1’.
 deploy_target_bucket* – the name of the S3 bucket to which the deployment framework uploads
a bundle. After that, the bundle is used for deployment process. The parameter should specify a
bucket name from the account in which you want to deploy resources.
 resources_suffix (max 5 characters) – the additional name suffix for resource to be deployed. For
example, you want to deploy an S3 bucket in different regions. The bucket name must be unique
for all AWS accounts, so you need to deploy it with different names. In this case you must use
different suffixes for the AWS resource (S3 bucket) .json description to be deployed. The suffix
value will be added to AWS unique (S3 buckets) and region-independent (IAM roles, policies, users
etc.) resources. For example, if you named an S3 bucket “notification-metadata” and use ‘-fr’ as a
suffix, the final name will be “notification-metadata-fr”.
 resources_prefix (max 5 characters) – the additional name prefix for resource to be deployed. For
example, you want to deploy an S3 bucket to different regions. The bucket name must be unique
for all AWS accounts, so you need to deploy it with different names. In this case you must use
different prefixes for the AWS resource (S3 bucket) .json description to be deployed. The suffix
value will be added to AWS unique (S3 buckets) and region-independent (IAM roles, policies, users
etc.) resources. For example, if you named an S3 bucket “notification-metadata” and use ‘sndc-’
as a prefix, the final name will be “sndc-notification-metadata”.
Please note that you can define both prefix and suffix. In this case,
the final resource name will be defined using the next formula (strings
concatenation):
Resource name to be deployed = prefix + resource name in
description + suffix
```

```
 build_projects_mapping – if you have AWS Lambda resources to be deployed to the AWS
account, you can use the framework to build Lambdas. It can build a deployment package
automatically for Python and Java languages. For each language that framework can automatically
pack and after use in deployment we have a list of rules and requirements to follow.
The parameter format: Build tool:path to the project (the relative path from the project_path
property)
Example:
mvn:/java-demo;python:/python-demo
Supported build tools: mvn, python
```
```
Please note that there are specific requirements your Lambdas should meet, so that they can be
processed by the framework. You can find the details on these requirements in this section.
```
#### 2.3.2 Access Settings

The Syndicate accesses AWS using the IAM user credentials provided in the sdct.conf file, in one of the
following ways:

```
 With AWS access and secret keys belonging to a user that has the necessary permissions level.
It is recommended to use the credentials of the user with admin permissions, to enable the full-
scope performance of the framework. However, in case such approach cannot be used (for security
reasons, for example), you can use a policy with minimum necessary permissions (see the policy
details here).
```
```
 With an access role which will be assumed by the framework. In such case, the access and secret
keys can belong to a user with either admin permissions or a simple policy where the only allowed
action is “sts:AssumeRole” (see the policy details here).
The role should have either admin permissions (recommended), or the policy with minimum
necessary permissions (see the policy details here).
If the role is specified, the deployment framework will assume the role at each command call, get
temporary credentials for an hour and use them.
```
#### 2.3.3 Configuration Example

Below, you can find an example of the sdct.conf configuration file:

# base path of the projects (python/java)
project_path=/var/lib/jenkins-slave/workspace/Dev_Deploy_resources_new

resources_suffix=-eoos
resources_prefix=sndc-

# base config data
region=eu-central- 1
deploy_target_bucket=artifactory-bucket
account_id=


access_role=MyDeploymentRole
aws_access_key_id=TYPE_YOUR_ACCESS_KEY_ID
aws_secret_access_key= TYPE_YOUR_SECRET_ACCESS_KEY

# build configuration
build_projects_mapping=mvn:/java-demo;python:/python-demo

### 2.4 Syndicate Operation Files

The deployment framework detects .json files in the folder containing AWS resource meta descriptions.
Each AWS resource has an individual resource description (mapping and examples will be provided below).

There are two types of operation files containing the infrastructure descriptions, which the developer should
create to enable correct deployment:

1. deployment_resources.json - The file includes the name of the resources to be deployed in
    AWS and their configuration. The details on how each of the resources should be described are
    given in this section. You can also find the complete file example here.
    There can be any number of such files in the project.
2. <filename_beginning>_lambda_config.json - The file containing a description of a specific
    Lambda. There should be such a file for each Lambda written in Python (not needed for Java-
    based ones).
    You can find the example here.

During the deployment (within the build_bundle command execution), Syndicate combines all the artifacts
(.var, .jar, .zip files, etc.) into a bundle, and creates the main bundle file - build_meta.json. The file lists all
AWS resources described in the detected operation files.