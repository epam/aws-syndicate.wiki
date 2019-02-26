### 4.1 Lambda

**“resource_type”: “lambda”**

`{`
`"version": "lambda_version", * Lambda version. Is used at artifact`
`build. Required for Python`
`"name": "lambda_name", * Lambda name. Required for Python`
`"lambda_path": "" * The relative path to the Lambda handler`
`within the Python project. Required for`
`Python`
`"func_name": "lambda_handler", * Function handler name. Required.`
`"resource_type": "lambda", - Resource type.`
`"iam_arn_role": "role_name", * Role name. Required`
`"runtime": "nodejs|nodejs4.3| * Lambda executive environment. Required.`
`nodejs6.10|nodejs8.10|java8|`
`python2.7|python3.6|`
`dotnetcore1.0|dotnetcore2.0|`
`dotnetcore2.1|nodejs4.3-edge|`
`go1.x",`
`"memory": 128, * Lambda memory. Required.`
`"timeout": 300, * The function execution time at which`
`Lambda should terminate the function.`
`Required.`
`"deployment_package": * Artifact name. Required for Java.`
`"package_name.jar",`
`"concurrent_executions": 1, - Maximum lambda quantity per unit time.`
`"dependencies": [ - Lambda dependencies.`

`{`
`"resource_name": "table_name",`
`"resource_type": "dynamodb_table"`
`},`
`{`
`"resource_name": "bucket_name",`
`"resource_type": "s3_bucket"`
`},`
`{`


`"resource_name": "rule_name",`
`"resource_type": "cloudwatch_rule"`
`},`
`{`
`"resource_name": "topic_name",`
`"resource_type": "sns_topic"`
`},`
`{`
`"resource_name": "stream_name",`
`"resource_type": "kinesis_stream"`
`}`
`...`
`],`
`"event_sources": [ - Lambda subscriptions.`
`{`
`"target_table": "table_name", - The name of the table name, to which`
`the Lambda is subscribed`
`"resource_type": - Resource type.`
`"dynamodb_trigger",`
`"batch_size": 1 - Entry quantity, processed during one`
`Lambda call.`
`},`
`{`
`"target_rule": "rule_name", - CloudWatch rule name.`
`"resource_type":`
`"cloudwatch_rule_trigger" - Resource type.`
`},`
`{`
`"target_bucket": "bucket_name", - S3 bucket name.`
`"resource_type": "s3_trigger", - Resource type.`
`"s3_events": - The list of the events, to which`
`the Lambda listens.`
`["s3:ReducedRedundancyLostObject'|`
`s3:ObjectCreated:*|`
`s3:ObjectCreated:Put|`
`s3:ObjectCreated:Post|`
`s3:ObjectCreated:Copy|`
`s3:ObjectCreated:CompleteMultipartUpload|`
`s3:ObjectRemoved:*|`
`s3:ObjectRemoved:Delete|`
`s3:ObjectRemoved:DeleteMarkerCreated"]`
`},`
`{`
`"target_topic": "topic_name", - The name of the SNS topic to which`
`the Lambda is subscribed`
`"resource_type": - Resource type.`


`"sns_topic_trigger",`
`"region": /"all"/"region_name"/ - The name of the region in which the`
`topic is deployed.`
`["region_name1", ..]`
`},`
`{`
`"resource_type" : - Resource type.`
`"kinesis_trigger",`
`"target_stream" : - Kinesis stream name.`
`"stream_name",`
`"batch_size" : 100, - The quantity of the entries processed`
`in one Lambda call.`
`"starting_position" : "LATEST" - The position at which the entry`
`(allowed: TRIM_HORIZON, processing starts.`
`AT_TIMESTAMP, LATEST)`
`},`
`{`
`"resource_type" : "sqs_trigger", - Resource type.`
`"target_queue" : "queue_name", - SQS queue name.`
`"batch_size" : 100, - The quantity of entries, processed`
`during one Lambda call`
`}`

`...`
`],`
`"env_variables": { - Environment variables (key-value`
`mapping).`
`"var_name": "var_value"`
`}`
`}`

Here we have Lambda description with event sources. The trigger field is "target_...".

This target resource must be specified in "dependencies" and the full resource configuration must be
described in deployment_resources.json.

Examples:

"put_dynamodb_item": {
"name": "put_dynamodb_item",
"file_name": "handler.py",
"memory": 128,
"env_variables": {
"region": "${region}"
},
"iam_role_name": "PutItemToDynamoRole",
"lambda_path": "",
"version": "1.0",
"timeout": 300,


"func_name": "handler.lambda_handler",
"dependencies": [
{
"resource_name": "Notifications",
"resource_type": "dynamodb_table"
}
],
"runtime": "python2.7",
"resource_type": "lambda"
}

"dynamodb_item_processor": {
"security_group_ids": [],
"name": "dynamodb_item_processor",
"event_sources": [
{
"batch_size": 1,
"target_table": "Notifications",
"resource_type": "dynamodb_trigger"
}
],
"func_name": "com.aws.syndicate.demo.PutFileToS3BucketHandler",
"env_variables": {
"notification_bucket": "${notification_bucket}",
"region": "${region}"
},
"iam_role_name": "PutObjectToS3Role",
"lambda_path": "D:\\test-project\\demo-java",
"version": "1.0-SNAPSHOT",
"timeout": 300,
"memory": 1024,
"dependencies": [
{
"resource_name": "Notifications",
"resource_type": "dynamodb_table"
}
],
"deployment_package": "syndicate-demo-1.0-SNAPSHOT.jar",
"runtime": "java8",
"subnet_ids": [],
"resource_type": "lambda"
}


### 4.2 Dynamo DB table

**“resource_type”: “** dynamodb_table **”**

"table_name": {
"resource_type": "dynamodb_table", * Table name. Required.
"hash_key_name": "hash_name", * Table hash key. Required.
"hash_key_type": "S/N/B", * Hash key type. Required.
"sort_key_name": "sort_name", - Table sort key. If not specified,
the table will have only a hash
key.
"sort_key_type": "S/N/B", - Sort key type. Required if sort key
name is specified.
"read_capacity": 25, - The maximum number of strongly
consistent reads that can be
performed per second. If not
specified, sets the default value
to 1.
"write_capacity": 25 - The maximum number of writing
processes consumed per second. If
not specified, sets the default
value to 1.
"global_indexes": [ - Table indexes. May contain several
objects.
{
"name": "m-index", * Index name. Required.
"index_key_name": "m", * Index hash key. Required
"index_key_type": "S", * Hash key index type. Required
"index_sort_key_name": "im", - Index sort key.
"index_sort_key_type": "S" - Sort key type. Required if sort
name is specified.
}
],
“autoscaling”: [ - Table autoscaling configuration
{
"resource_name": "table", * Resource name. Required.
"min_capacity": 1, * Minimum capacity level. Required.
"max_capacity": 100, * Maximum capacity level. Required.
"role_name": "autoscaling_db", * The name of the role, which
performs autoscaling.
Required.
"config": { * Unit configuration. Required.
"target_utilization": 75, * target utilization in
autoscaling. Required.
"policy_name": "Roles_rcu" - Autoscaling policy name.
},


"dimension": "dynamodb:table:ReadCapacityUnits" - Autoscaling
dimension
}]

Here we have a Dynamo DB table description. "sort_key_name" and "sort_key_type" are not required
because a table can be created without a sort key definition.

Example:

"Roles": {
"read_capacity": 5,
"hash_key_name": "n",
"autoscaling": [
{
"resource_name": "Roles",
"min_capacity": 1,
"max_capacity": 100,
"role_name": "autoscaling_db",
"config": {
"target_utilization": 75,
"policy_name": "Roles_rcu"
},
"dimension": "dynamodb:table:ReadCapacityUnits"
}
],
"write_capacity": 1,
"resource_type": "dynamodb_table",
"hash_key_type": "S"
}


### 4.3 Dynamo DB stream

**“resource_type”: “** dynamodb_stream **”**

"table_stream": {
"resource_type": "dynamodb_stream", * Resource type. Required
"table": "table_name", * The name of the table, for which
the the stream is enabled. Required.
"stream_view_type": - Stream type. If not specified,
"NEW_AND_OLD_IMAGES/KEYS_ONLY/ the default value is set to
NEW_IMAGE/OLD_IMAGE" NEW_AND_OLD_IMAGES.
}

Example:

"RunInstancesStream": {
"table": "RunInstancesEvents",
"resource_type": "dynamodb_stream",
"stream_view_type": "NEW_IMAGE" }


### 4.4 CloudWatch Event Rule

"resource_type": "cloudwatch_rule"

Rule types:

- schedule

"rule_name": {
"resource_type": "cloudwatch_rule", * Resource type. Required.
"rule_type": "schedule", * Rule type. Required.
"expression": "rate(1 hour)" * Rule expression (cron schedule).
Required.
"region": /"all"/"region_name"/ - The region where the rule is
deployed. If not specified
["region_name1", ..] the default value is taken from
sdct.conf.
}

- ec

"rule_name": {
"resource_type": "cloudwatch_rule", * Resource type. Required.
"rule_type": "ec2", * Rule type. Required.
"instance_ids": ['id-1111', ...], - The list of EC2 instances, to
which the rule is bound.
If not specified, the default
value is set to 'any'.
"instance_states": [...] - EC2 instance states, which are
monitored by the rule. If not
specified, the default value is
set to 'any'.
"region": /"all"/"region_name"/ - The region, where the rule is
["region_name1", ..] deployed. If not specified, the
default value is taken from
sdct.conf.
}

- api call

"rule_name": {
"resource_type": "cloudwatch_rule", * Resource type. Required.
"rule_type": "api_call", * Rule type. Required.
"aws_service": "aws_service_name"", * The name of the AWS service,
which the rule listens to.


"operations": [...] - The actions monitored by rule.
If not specified, the default
value is set to 'any'.
"region": /"all"/"region_name"/
["region_name1", ..] - The region where the rule is
["region_name1", ..] deployed. If not specified,
the default value is set from
sdct.conf.
}

Example:

"weekly_report_event": {
"rule_type": "schedule",
"expression": "cron(0 8? * MON *)",
"resource_type": "cloudwatch_rule"
}


### 4.5 S3 Bucket

**“resource_type”: “s3_bucket”**

"bucket_name": {
"resource_type": "s3_bucket", * Resource type.
"location": "eu-west-1/us-west-1/ - The region, where the bucket is
us-west-2/ap-south-1/ap-southeast-1/ created, the default value is the
ap-southeast-2/ap-northeast-1/ region set in sdct.conf
sa-east-1/cn-north-1/eu-central-1"
"acl": "private|public-read| - The canned ACL to be applied to
public-read-write|authenticated-read" the bucket.
"policy": { - IAM policy to be attached to the
"Version": "2008- 10 - 17", bucket.
"Id": "PolicyForCloudFrontPrivateContent",
"Statement": [
{
"Action": "s3:GetObject",
"Principal": "*",
"Resource": "arn:aws:s3:::${ui_bucket}/**",
"Effect": "Allow",
"Sid": "1"
}
]
}
}

Example:

"${ui_bucket}": {
"policy": {
"Version": "2008- 10 - 17",
"Id": "PolicyForCloudFrontPrivateContent",
"Statement": [
{
"Action": "s3:GetObject",
"Principal": "*",
"Resource": "arn:aws:s3:::${ui_bucket}/**",
"Effect": "Allow",
"Sid": "1"
}
]
},
"resource_type": "s3_bucket",
"acl": "public-read"
}


### 4.6 API Gateway

"resource_type": "api_gateway"

"api_name": {
"deploy_stage": "dev", * The stage of the deployed API.
Required
"resource_type": "api_gateway", * Required.
"dependencies": [ - Not required.
{
"resource_name": "lambda_name",
"resource_type": "lambda"
}
...
],
"resources": { * Required.
"/path": {
"enable_cors": true, - Enables CORS on the resource
methods.
"POST|GET|DELETE|PUT|HEAD|
PATCH|ANY":{
"authorization_type": - The method's authorization type
" AWS_IAM|CUSTOM| (sets the default value to
COGNITO_USER_POOLS", 'NONE').
"api_key_required": - Specifies whether the method
true|false required a valid ApiKey
(the default value is set to
'false').

"method_request_parameters": { A key-value map defining
required or optional method request
parameters that can be accepted by
API Gateway. A key defines a method
request parameter name matching the
pattern
method.request.{location}.{name},
where location is query string,
path, or header and name is a valid
and unique parameter name. The
value associated with the key is a
Boolean flag indicating whether the
parameter is required (true) or
optional (false)- not required (is
not set).
"method.request.querystring.param_name": true|false
...


##### }

"method_request_models":{ Specifies the Model resources
used for the request's content type

- not required (is not set)
"string": "string"
...
},
"integration_type": * The resource to which the method
    "lambda|service|mock|http", is connected. Required
"lambda_name": "name", * Lambda name. Required if
integration type is lambda
"enable_proxy": true|false - Present if only integration_type
is Lambda
"integration_request_body_template": { - Represents a map of
Velocity templates that are
applied on the request payload
based on the of the Content-Type
header sent by the client (is not
set).
"application/json": "..",
}
"integration_passthrough_behavior": - Specifies how the
method request "WHEN_NO_MATCH|
WHEN_NO_TEMPLATES| NEVER" body of
an unmapped content type is passed
through the integration request
to the back end without any
transformation. (The default value
is set to 'WHEN_NO_MATCH')
"lambda_region": lambda can be located in different
"one_of_the_aws_region", * The Region, which value you can
    override from m3config.conf.
    Required (if Lambda is not in the
    same region as API).
"responses": [ - Method responses (sets default
response with '200' status code)
{
"status_code": "status_code"
"response_parameters": {
"string": "string",
...
}
"response_models": {
"string": "string"
...
}


##### },

##### ...

- There can be several responses
]
integration_responses: [ - Integration method responses
(sets the default response
with '200' status code and
without Lambda regex).
{
"status_code": * Required.
"status_code", - Not required.
"lambda_error_regex":
"..",
"response_parameters": { - Not required.
"string": "string",
...
}
"response_templates":{ - Not required.
"string": "string",
...
}
},
...
- There can be several
integration responses.

],
"default_error_pattern": - Not required (if you did not
true - specify integration_responses and
responses, you can choose
} default).
}
}
}

Here we have an API Gateway description. This resource can be described in different
deployment_resources.json files, part of API can be in one file, and another part - in another file. The
'resources' field can include not limited amount of resource paths.

Example:

"syndicate-demo-api": {
"deploy_stage": "prod",
"dependencies": [
{
"resource_name": "put_dynamodb_item",


"resource_type": "lambda"
}
],
"resources": {
"/notications": {
"enable_cors": true,
"POST": {
"integration_request_body_template": {},
"authorization_type": "AWS_IAM",
"integration_type": "lambda",
"method_request_parameters": {},
"default_error_pattern": true,
"integration_passthrough_behavior": "WHEN_NO_TEMPLATES",
"lambda_name": "put_dynamodb_item"
}
}
},
"resource_type": "api_gateway"
}


### 4.7 SNS Topic

"resource_type": "sns_topic"

"topic_name": {
"resource_type": "sns_topic" * Resource type. Required.
"region": /"all"/"region_name"/ * Region name, where it should be
deployed. Required.
["region_name1", ..] - SNS topic (the default value is
set from sdct.conf).
"event_sources": [ - SNS topic subscriptions
{ configuration.
"target_rule": "rule_name",
"resource_type": "cloudwatch_rule_trigger"
}
]
}

Example:

"stackAuditTopic": {
"region": "all",
"resource_type": "sns_topic"
}


### 4.8 CloudWatch Alarm

"resource_type": "cloudwatch_alarm"

"alarm_name": {
"metric_name": "name", * The metric name. Required.
"resource_type": "cloudwatch_alarm" * Resource type. Required.
"namespace": "namespace", * The namespace for the metric
associated with the alarm.
Required.
"period": 1200, (sec) * The period, in seconds, over which
the specified statistic is applied.
Valid values are 10, 30, and any
multiple of 60. Required.
"evaluation_periods": 1, * A number of periods over which
data is compared to the specified
threshold. Required.
"threshold": 1.0, * The value to compare with the
specified statistic. Required.
"comparison_operator": * An arithmetic operation to use when
"GreaterThanOrEqualToThreshold| comparing the specified statistic
GreaterThanThreshold| and threshold. The specified
LessThanThreshold| statistic value is used as the
LessThanOrEqualToThreshold", first operand. Required.
"statistic": "SampleCount| * The statistic for the metric
Average|Sum|Minimum|Maximum", associated with the alarm, other
than percentile. For percentile
statistics, use ExtendedStatistic.
Required.
"sns_topics": ['topic_name'] - The actions to execute when this
alarm transitions to an OK state
from any other state. Each action
is specified as a name of SNS
topics.

}

Example:

"alarm_name": {
"metric_name": "db_alarm",
"resource_type": "cloudwatch_alarm"
"namespace": "db",
"period": 1200,
"evaluation_periods": 1
"threshold": 1.0,
"comparison_operator": "GreaterThanOrEqualToThreshold ",


"statistic": "SampleCount ",
"sns_topics": [“audit_topic»]
}


### 4.9 Kinesis Stream

"resource_type": "kinesis_stream"

"stream_name": {
"resource_type": "kinesis_stream", * Resource type. Required.
"shard_count": 2 * Number of shards that the stream
uses. Required.
}

Example:

"audit_stream": {
"resource_type": "kinesis_stream",
"shard_count": 1
}


### 4.10 IAM Policy

"resource_type": "iam_policy"

“policy_name”: {
"resource_type": "iam_policy", * Resource type. Required.
"policy_content": { * IAM policy content. Required.
...
}
}

Example:

"AutoscalingDynamoRead": {
"resource_type": "iam_policy",
"policy_content": {
"Version": "2012- 10 - 17",
"Statement": [
{
"Action": [
"dynamodb:DescribeTable",
"cloudwatch:GetMetricStatistics",
"cloudwatch:DescribeAlarms"
],
"Resource": "*",
"Effect": "Allow"
}
]
}
}


### 4.11 IAM Role

"resource_type": "iam_role"

"role_name": {
"predefined_policies": [ - Managed IAM policies list.
"policy_name"

],
"principal_service": "lambda", - Service which uses the role.

"custom_policies": [ - Customer AWS policies names.
"LambdaBasicExecution",
"S3Read",
"SNSWrite",
"CloudFormationResourceCreationPolicyWrite"
],
"resource_type": "iam_role", * Resource type. Required.
"allowed_accounts": [ - The list of accounts, which can
assume the role.
"123456789123"
],
" **external_id** ": "your_id", - External ID in role.
" **instance_profile** ": true|false, - If true, instance profile with
role name is created.
" **trusted_relationships** ": {} - The .json-file of the trusted
relationships to be attached.
}

Example:

"lr_run_terraform_template": {
"predefined_policies": [
"AmazonSQSFullAccess"
],
"principal_service": "lambda",
"custom_policies": [
"LambdaBasicExecution",
"S3Read",
"SNSWrite",
"CloudFormationResourceCreationPolicyWrite"
],
"resource_type": "iam_role",
"allowed_accounts": [
"${account_id}"
]
}


### 4.12 Step Functions Activity

"resource_type": "state_activity"

"activity_name": {
"resource_type": "state_activity", * Resource type. Required.
}

Example:

"approval_activity": {
"resource_type": "state_activity"
}


### 4.13 SQS

"resource_type": "sqs_queue"

"audit-queue-name": {
"region": "eu-west-1", - The region, where the queue is
deployed (the default value is the
region from sdct.conf).
"fifo_queue": true|false, - If true, the queue is FIFO (the default
value is false).
"visibility_timeout": 300, - The visibility timeout for the queue.
"resource_type": "sqs_queue", * Resource type. Required.
"delay_seconds": 30, - The length of time, in seconds, for
which the delivery of all messages in
the queue is delayed
"maximum_message_size": 1024, - The limit of how many bytes a message
can contain before Amazon SQS rejects
it.
"message_retention_period": 60, - The length of time, in seconds, for
which Amazon SQS retains a message.
"policy": {}, - The queue's policy. A valid AWS policy.

"receive_message_wait_time_seconds": 15, - The length of time, in
seconds, for which a "ReceiveMessage"
action waits for a message to arrive.
"redrive_policy": { - Not required.
"deadLetterTargetArn": * The Amazon Resource Name (ARN) of the
"arn", dead-letter queue to which Amazon SQS
moves messages after the value of
maxReceiveCount is exceeded.
"maxReceiveCount": 5 * The number of times a message is
delivered to the source queue before
being moved to the dead-letter queue.
},
"kms_master_key_id": - The ID of an AWS-managed customer
"alias/aws/sqs", master key (CMK) for Amazon SQS or
a custom CMK.
"kms_data_key_reuse_period_seconds": 60 - The length of time, in seconds,
for which Amazon SQS can reuse a
data key to encrypt or decrypt
messages before calling AWS KMS again.
"content_based_deduplication": - Enables content-based.
true|false
}


Example:

"${terraform-queue-name}": {
"region": "eu-west-1",
"fifo_queue": true,
"visibility_timeout": 300,
"resource_type": "sqs_queue"
}


### 4.14 Step Functions

"resource_type": "step_functions"

"resource_type": "cloudwatch_rule_trigger"

"state_machine_collect_reports": { * The Amazon States Language
"definition": { definition of the state machine.
... Required.
},
"iam_role": "state_machine_role", * IAM role to use for this state
machine. Required.
"resource_type": "step_functions",* Resource type. Required.
"event_sources": [ - Subscriptions.
{
"input": { * Input to Cloudwatch rule.
"event": "weekly_instance_audit_report" Required.
},
"iam_role": * IAM role name to use for this
lr_start_state_machine", state machine. Required.

"resource_type": * Resource type. Required.
"cloudwatch_rule_trigger",

"target_rule": * Name of the CloudWatch
"weekly_report_event" rule. Required.

}
]
}

Example:

"state_machine_collect_nessus_reports": {
"definition": {
"States": {
"GoogleMatchState": {
"InputPath": "$.lambdaPayload",
"End": true,
"Type": "Task",
"Lambda": If the field is present, Lambda
"lambda_collect_google_nessus_reports" function is attached to the
state (in the same way the Activity
field can be represented)

},
"ChoiceState": {
"Default": "DefaultState",


"Type": "Choice",
"Choices": [
{
"Variable": "$.cloud",
"StringEquals": "AWS",
"Next": "AwsMatchState"
},
{
"Variable": "$.cloud",
"StringEquals": "Google",
"Next": "GoogleMatchState"
}
]
},
"AwsMatchState": {
"InputPath": "$.lambdaPayload",
"End": true,
"Type": "Task",
"Lambda": "lambda_collect_aws_nessus_reports"
},
"DefaultState": {
"Cause": "No Matches!",
"Type": "Fail"
},
"WaitState": {
"SecondsPath": "$.timeToWaitInSeconds",
"Type": "Wait",
"Next": "ChoiceState"
}
},
"StartAt": "WaitState"
},
"dependencies": [
{
"resource_name": "lambda_collect_aws_nessus_reports",
"resource_type": "lambda"
},
{
"resource_name": "lambda_collect_google_nessus_reports",
"resource_type": "lambda"
}
],
"iam_role": "state_machine_role",
"resource_type": "step_functions"
}


### 4.15 Cognito

"resource_type": "cognito_federated_pool"

"maestro3_epam_opensource": {
"auth_role": "cognito_auth", - IAM role for authorized users.
"unauth_role": "cognito_auth", - IAM role for unauthorized users.
"open_id_providers": [ - A list of OpendID Connect
providers.
"accounts.google.com"
],
"provider_name": "login.m3.com", - Developer provider name.
"resource_type": * Resource type. Required.
"cognito_federated_pool"
}

Example:

"maestro3_epam_opensource": {
"auth_role": "cognito_auth",
"open_id_providers": [
"accounts.google.com"
],
"provider_name": "login.m3.com",
"resource_type": "cognito_federated_pool"
}


### 4.16 SNS Application

"resource_type": "sns_application"

"mobile-app": {
"platform": * SNS application platform.
"GCM|ADM|APNS|APNS_SANDBOX|GCM", Required.

"region": "eu-central-1", - Regions name/list, where the
application is deployed (if not
stated, is deployed only in the
region).
"resource_type": * Resource type. Required.
"sns_application",
"attributes": { * SNS application attributes.
"attr_name": "attr_value" Required.
...
}
}

Example:

"mobile-app": {
"platform": "GCM",
"region": "eu-central-1",
"resource_type": "sns_application",
"attributes": {
"PlatformCredential": "${google_api_key}"
}
}


### 4.17 Elastic Beanstalk

"resource_type": "beanstalk_app"

"aws_csv_billing": {
"resource_type": "beanstalk_app", * Resource type. Required.
"deployment_package": * Application artifact name.
Required.
"m3-server-1.0.0.war", *
"env_name": "m3-billing-env", * EBS environment name. Required.
"notification_topic": - SNS topic name to configure
"ebs_notification", notifications.
"ec2_key_pair": "m3_deployment", * EC2 key to run an instance.
Required.
"ec2_role": "ebs_instance_role", * EC2 instance role. Required.
"ebs_service_role": "ebs_service_role",* EBS service role. Required.
"tier": { * EBS tier. Required.
"Name": "WebServer",
"Type": "Standard"
},
"stack": "64bit Amazon Linux 2017.03 * EBS stack. Required.
v2.6.3 running Tomcat 8 Java 8",

"env_settings": [ - If specified, AWS Elastic
Beanstalk sets the specified
configuration options to the
requested value in the
configuration set for the new
environment.
{
"OptionName": "Availability Zones",
"ResourceName": "AWSEBAutoScalingGroup",
"Namespace": "aws:autoscaling:asg",
"Value": "Any"
}
...
]
}

Example:

"aws_csv_billing": {
"resource_type": "beanstalk_app",
"deployment_package": "m3-server-1.0.0.war",
"env_name": "m3-billing-env",
"notification_topic": "ebs_notification",
"ec2_key_pair": "m3_deployment",


"ec2_role": "ebs_instance_role",
"ebs_service_role": "ebs_service_role",
"tier": {
"Name": "WebServer",
"Type": "Standard"
},
"stack": "64bit Amazon Linux 2017.03 v2.6.3 running Tomcat 8 Java 8",
"env_settings": [
{
"OptionName": "Availability Zones",
"ResourceName": "AWSEBAutoScalingGroup",
"Namespace": "aws:autoscaling:asg",
"Value": "Any"
},
{
"OptionName": "Cooldown",
"ResourceName": "AWSEBAutoScalingGroup",
"Namespace": "aws:autoscaling:asg",
"Value": "360"
},
{
"OptionName": "MaxSize",
"ResourceName": "AWSEBAutoScalingGroup",
"Namespace": "aws:autoscaling:asg",
"Value": "1"
},
{
"OptionName": "MinSize",
"ResourceName": "AWSEBAutoScalingGroup",
"Namespace": "aws:autoscaling:asg",
"Value": "1"
},
{
"OptionName": "ImageId",
"ResourceName": "AWSEBAutoScalingLaunchConfiguration",
"Namespace": "aws:autoscaling:launchconfiguration",
"Value": "ami-ebd02392"
},
{
"OptionName": "InstanceType",
"Namespace": "aws:autoscaling:launchconfiguration",
"Value": "t2.micro"
},
{
"OptionName": "MonitoringInterval",
"ResourceName": "AWSEBAutoScalingLaunchConfiguration",
"Namespace": "aws:autoscaling:launchconfiguration",


"Value": "5 minute"
},
{
"OptionName": "RollingUpdateEnabled",
"ResourceName": "AWSEBAutoScalingGroup",
"Namespace": "aws:autoscaling:updatepolicy:rollingupdate",
"Value": "false"
},
{
"OptionName": "RollingUpdateType",
"ResourceName": "AWSEBAutoScalingGroup",
"Namespace": "aws:autoscaling:updatepolicy:rollingupdate",
"Value": "Time"
},
{
"OptionName": "HooksPkgUrl",
"Namespace": "aws:cloudformation:template:parameter",
"Value": "https://s 3 - eu-west-1.amazonaws.com/elasticbeanstalk-env-
resources-eu-west-1/stalks/eb_tomcat_4.0.1.148.17/lib/hooks.tar.gz"
},
{
"OptionName": "InstancePort",
"Namespace": "aws:cloudformation:template:parameter",
"Value": "80"
},
{
"OptionName": "JVMOptions",
"Namespace": "aws:cloudformation:template:parameter",
"Value": "XX:MaxPermSize=64m,Xmx=256m,JVM Options=,Xms=256m"
},
{
"OptionName": "Application Healthcheck URL",
"Namespace": "aws:elasticbeanstalk:application",
"Value": ""
},
{
"OptionName": "DeleteOnTerminate",
"Namespace": "aws:elasticbeanstalk:cloudwatch:logs",
"Value": "false"
},
{
"OptionName": "RetentionInDays",
"Namespace": "aws:elasticbeanstalk:cloudwatch:logs",
"Value": "7"
},
{


"OptionName": "StreamLogs",
"Namespace": "aws:elasticbeanstalk:cloudwatch:logs",
"Value": "false"
},
{
"OptionName": "BatchSize",
"Namespace": "aws:elasticbeanstalk:command",
"Value": "100"
},
{
"OptionName": "BatchSizeType",
"Namespace": "aws:elasticbeanstalk:command",
"Value": "Percentage"
},
{
"OptionName": "IgnoreHealthCheck",
"Namespace": "aws:elasticbeanstalk:command",
"Value": "false"
},
{
"OptionName": "Timeout",
"Namespace": "aws:elasticbeanstalk:command",
"Value": "600"
},
{
"OptionName": "JVM Options",
"Namespace": "aws:elasticbeanstalk:container:tomcat:jvmoptions",
"Value": ""
},
{
"OptionName": "XX:MaxPermSize",
"Namespace": "aws:elasticbeanstalk:container:tomcat:jvmoptions",
"Value": "64m"
},
{
"OptionName": "Xms",
"Namespace": "aws:elasticbeanstalk:container:tomcat:jvmoptions",
"Value": "256m"
},
{
"OptionName": "Xmx",
"Namespace": "aws:elasticbeanstalk:container:tomcat:jvmoptions",
"Value": "256m"
},
{
"OptionName": "DefaultSSHPort",
"Namespace": "aws:elasticbeanstalk:control",


"Value": "22"
},
{
"OptionName": "LaunchTimeout",
"Namespace": "aws:elasticbeanstalk:control",
"Value": "0"
},
{
"OptionName": "LaunchType",
"Namespace": "aws:elasticbeanstalk:control",
"Value": "Migration"
},
{
"OptionName": "RollbackLaunchOnFailure",
"Namespace": "aws:elasticbeanstalk:control",
"Value": "false"
},
{
"OptionName": "EnvironmentType",
"Namespace": "aws:elasticbeanstalk:environment",
"Value": "SingleInstance"
},
{
"OptionName": "GzipCompression",
"Namespace": "aws:elasticbeanstalk:environment:proxy",
"Value": "true"
},
{
"OptionName": "ProxyServer",
"Namespace": "aws:elasticbeanstalk:environment:proxy",
"Value": "apache"
},
{
"OptionName": "HealthCheckSuccessThreshold",
"Namespace": "aws:elasticbeanstalk:healthreporting:system",
"Value": "Ok"
},
{
"OptionName": "SystemType",
"Namespace": "aws:elasticbeanstalk:healthreporting:system",
"Value": "enhanced"
},
{
"OptionName": "LogPublicationControl",
"Namespace": "aws:elasticbeanstalk:hostmanager",
"Value": "false"


##### },

##### {

"OptionName": "ManagedActionsEnabled",
"Namespace": "aws:elasticbeanstalk:managedactions",
"Value": "false"
},
{
"OptionName": "InstanceRefreshEnabled",
"Namespace": "aws:elasticbeanstalk:managedactions:platformupdate",
"Value": "false"
},
{
"OptionName": "Automatically Terminate Unhealthy Instances",
"Namespace": "aws:elasticbeanstalk:monitoring",
"Value": "true"
},
{
"OptionName": "Notification Protocol",
"Namespace": "aws:elasticbeanstalk:sns:topics",
"Value": "email"
},
{
"OptionName": "XRayEnabled",
"Namespace": "aws:elasticbeanstalk:xray",
"Value": "false"
},
{
"OptionName": "EnvironmentVariables",
"Namespace": "aws:cloudformation:template:parameter",
"Value": "HOME_REGION="
},
{
"OptionName": "HOME_REGION",
"Namespace": "aws:elasticbeanstalk:application:environment",
"Value": "${billing_home_region}"
},
{
"OptionName": "EnvironmentVariables",
"Namespace": "aws:cloudformation:template:parameter",
"Value": "HOME_ACCOUNT_ID="
},
{
"OptionName": "HOME_ACCOUNT_ID",
"Namespace": "aws:elasticbeanstalk:application:environment",
"Value": "${billing_home_account_id}"
}
] }


### 4.18 EC2 Instance................................................................................................................................

" resource_type ": " ec2_instance "

"admin-instance": {
"security_group_names": [ - Security group names.

"sg_name"
],
"security_group_ids": [ - Security group IDs.
"${customer_sg_id}"
],
"availability_zone": "eu-west-1a",- Availability zone.
"instance_type": "t2.micro", * Instance type. Required.
"subnet_id": "${admin_subnet_id}",- Subnet ID (needed
if availability_zone is present).
"key_name":
"${admin_instance_key_name}", * SSH key. Required.
"image_id":
"${admin_instance_image}", * Image ID. Required.
"userdata_file": - File path to userdata
"admin_instance_userdata.sh", (file relative pathname from the
directory, which is set up in the
environmental variable
SDCT_CONF).
"resource_type": "ec2_instance", * Resource type. Required.
"disableApiTermination": - API termination protection
true|false,
"iam_role": "m3AdminInstanceRole" - Instance IAM role
}

Example:

"admin-instance": {
"security_group_ids": [
"${customer_sg_id}"
],
"instance_type": "t2.micro",
"subnet_id": "${admin_subnet_id}",
"key_name": "${admin_instance_key_name}",
"image_id": "${admin_instance_image}",
"userdata_file": "admin_instance_userdata.sh",
"resource_type": "ec2_instance",
"disableApiTermination": true,
"iam_role": "AdminInstanceRole"
}