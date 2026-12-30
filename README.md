
# api-platform-add-api-lambda

Lambda function to add an API to AWS API Gateway when it is published by the API Publisher.

The `event` for the Lambda function is an SQS message. The body of the SQS message is JSON following the OpenAPI specification.

### License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").
