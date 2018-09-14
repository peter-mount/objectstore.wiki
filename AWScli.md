The AWS Command Line Interface (CLI) is a unified tool to manage AWS services. With just one tool to download and configure, you can control multiple AWS services from the command line and automate them through scripts.

Version tested:
* aws-cli/1.11.13

## Download & Documentation

Available here: https://aws.amazon.com/cli/

Platforms supported:
* Linux
* OSx
* Windows

## Configuration

todo...

## Examples

All these define the endpoint with the --endpoint-url command line parameter, just replace the url with the one for your instance.

List buckets

    aws --endpoint-url http://127.0.0.1:9000 s3 ls

Create bucket

    aws --endpoint-url http://127.0.0.1:9000 s3 mb s3://test

Remove bucket

    aws --endpoint-url http://127.0.0.1:9000 s3 rb s3://test

Put object

    aws --endpoint-url http://127.0.0.1:9000 s3 cp file s3://test/file

Get object

    aws --endpoint-url http://127.0.0.1:9000 s3 cp s3://test/file file
