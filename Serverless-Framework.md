# Invoke Function in local

In Serverless Framework, the created function can be executed locally.

The execution example is as follows

```bash
sls invoke local -f fileChangePropagator --path src/functions/fileChangePropagator/mock.json
```

The data that becomes the input of the function at the time of execution is created as a file and specified by `--path`.

And the function to be executed is specified by `-f`

It is possible to pass data as an argument (write JSON as an argument), but it is not recommended because it will not be reproducible.

#### Reference
- https://www.serverless.com/framework/docs/providers/aws/cli-reference/invoke-local

## When specifying DynamoDBStream as the input of the function

TBD...

## When specifying S3Event as the input of the function

TBD...

## When specifying KinesisDatastream as the input of the function

TBD...

## When specifying SQSEvent as the input of the function

TBD...
