Below you can find the requirements Lambda functions should meet so that they can be used for automatic
artifacts build.

### 3.1 Python Lambdas

lambda_folder_name

|---lambda_handler.py

|--- lambda_config.json

|---requirements.txt

|---local_requirements.txt

|---deployment_resources.json

Structure requirements:

1. Lambda file should include a function with any name <lambda_func>(event, context). The
    function will be an entry point to the Lambda.
2. The root folder where the Lambda is stored should have a file named lambda_config.json which
    describes Lambda configuration in a specific format and lists all its dependencies and triggers.
3. Lambda module can include the requirements.txt file which lists external libraries, on which the
    Lambda code depends. If the file is added, all listed libraries will be added to the Lambda .zip.
    Otherwise, it is considered that the Lambda function does not have any external dependencies.
4. Lambda module can include the local_requirements.txt file which lists all modules from the project
    repository (paths to the modules), on which the Lambda code depends. If the file is there, all the
    listed modules will be added to the Lambda .zip. Otherwise, it is considered that the Lambda does
    not need any neighbor modules.

### 3.2 Java Lambdas

To enable convenient development of java-based Lambda functions, an additional Maven plugin was
created. It generates a Lambda meta description file during the java application build. The plugin includes
annotations, which are used as a basis for creation of Lambda meta descriptions.

To enable automatic meta description generation, the Lambdas comprising the Java application should
meet the following requirements:

1. Lambda handler must be marked with the @LambdaHandler annotation
2. The pom.xml Lambda module must include the following plugin:


<plugin>
<groupId>com.aws.syndicate</groupId>
<artifactId>deployment-configuration-maven-plugin</artifactId>
<version>1.04</version>
<configuration>
<packages>
<package>com.aws.syndicate.demo</package>
</packages>
</configuration>
<executions>
<execution>
<id>generate-config</id>
<phase>compile</phase>
<inherited>false</inherited>
<goals>
<goal>gen-deployment-config</goal>
</goals>
</execution>
</executions>
</plugin>

The Dependencies section should also include the annotations module:

<dependency>
<groupId>com.aws.syndicate</groupId>
<artifactId>deployment-configuration-annotations</artifactId>
<version>1.02</version>
</dependency>

The plugin configuration should include packages in which the plugin should look for Lambdas (in the
example above, this is the com.aws.syndicate.demo package).

On project build, the meta description file named deployment_resources.json is generated in the target
folder. It is further processed and used by the framework to deploy the Lambda resources to the account.

Annotations also allow to reference other resources mentioned in meta descriptions. There are different
annotations that allow to specify the configuration of Lambda functions.

The following annotations can be used (the required parameters are marked with an asterisk *):

1. @LambdaHandler – the anotation which marks the class as Lambda handler. The parameters
    are:
       a. lambdaName* – the name that is used on Lambda deployment
       b. roleName* - the name of the role under which the Lambda is executed.
       c. methodName **–** the name of the method within the current class that is used as a handler.
       d. timeout **–** the lambda function timeout (default value – 300 seconds)
       e. memory - the memory allocated to Lambda (default value – 1024 MB)
       f. regionScope - the region/regions to where the Lambda is deployed (the default value –
          RegionScope.DEFAULT means that the Lambda is deployed only to the region specified
          in the sdct.conf file during the deploy)
       g. subnets – the list of IDs of subnets where the Lambda is be placed to (default value – an
          empty list.)


```
h. SecurityGroupsIds – the list of the IDs of security groups to which the Lambda belongs
(default value – an empty list)
i. tracingMode – turns on the X-Ray for the Lambda.
```
2. @EnvironmentVariable - the annotation that allows to set environment variables in the Lambda
    configuration:
       a. key* - the environment variable key value.
       b. value* - the environment variable value.
    @EnvironmentVariables - the repeatable annotation
3. @DynamoDbTriggerSource - the annotation which allows to subscribe a Lambda to a DynamoDB
    stream:
       a. TargetTable* - the name of the table to which the Lambda subscribed as a trigger.
       b. batchSize* - the number of records passed to the Lambda as input.
    @DynamoDbTriggerSource - the repeatable annotation
4. @RuleEventSource - the annotation which allows to subscribe a Lambda to a CloudWatch rule.
    a. TargetRule – the name of the rule to which the Lambda is subscribed.
    @RuleEvents - a repeatable annotation
5. @S3EventSource - the annotation that allows to subscribe a Lambda to events in an S3 bucket
    a. targetBucket* - the name of the bucket to which the Lambda is subscribed.
    b. events * - the array of line-events that trigger the Lambda (for example,
       “ **s3:ObjectRemoved*”**
    @S3EventSource - the repeatable annotation
6. @SnsEventSource - the annotation which allows to subscribe a Lambda to an SNS topic:
    a. targetTopic* - the name of an SNS topic to which the Lambda function is subscribed.
    b. regionScope – the region or regions in which the SNS topic is located. The default value
       - RegionScope.DEFAULT means that the Lambda is deployed only to the SNS topic in the
       regions specified in the config during deploy.
    @SnsEvents - the repeatable annotation.
7. @SqsTriggerEventSource - the annotation that allows to subscribe the Lambda to an SQS queue:
    a. targetQueue* – the name of the SQS queue to which the Lambda is subscribed.
    b. batchSize* – the number of records passed used at the Lambda event.
    @SqsEvents - the repeatable annotation.
8. @LambdaConsurrency - the annotation that limits the maximum number of Lambda executions
    within a specified time unit.
       a. executions* – the maximum number of Lambda function executions within the specified
          time unit.
9. @DeadLetterConfiguration - the annotation that allows to configure DLQ for the Lambda.
    a. resourceType* – the DLQ type, SQS queue or an SNS topic
    b. resourceName* – the DLQ resource name.
10. @DependsOn - the annotation that allows to establish dependencies between resources that are
    to be deployed (for example, if a Lambda depends on a table, to make it easier for developers to
    orient in the dependencies, we can specify this table in the @DependsOn annotation):
       a. name* – the name of the resource in the meta description
       b. resourceType* - the type of the resource.


```
@Dependencies - the repeatable annotation.
After the plugin is run within the specified phase (for example – compile), the
deployment_resources.json file with Lambda functions meta descriptions is generated in the
target folder.
```