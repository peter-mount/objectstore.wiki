S3cmd is a free command line tool and client for uploading, retrieving and managing data in Amazon S3 and other cloud storage service providers that use the S3 protocol, such as Google Cloud Storage or DreamHost DreamObjects. It is best suited for power users who are familiar with command line programs. It is also ideal for batch scripts and automated backup to S3, triggered from cron, etc.

S3cmd is written in Python. It's an open source project available under GNU Public License v2 (GPLv2) and is free for both commercial and private use. You will only have to pay Amazon for using their storage.

Versions tested:
* 1.6.1-1 via apt-get
* 2.0.2 via sourceforge tar ball

## Installation
Install S3cmd from http://s3tools.org/s3cmd

# Configuration
We will run S3cmd against an object store on http://127.0.0.1:9000.

Note: The Access credentials shown in this example are dummy as we currently do not support authentication. When we do then you will need to add those to the config.

Edit the following fields in your s3cmd configuration file ~/.s3cfg

    # Setup endpoint
    host_base = play.minio.io:9000
    host_bucket = play.minio.io:9000
    bucket_location = us-east-1
    use_https = False
    
    # Setup access keys
    access_key = BKIKJAA5BMMU2RHO6IBB
    secret_key = V7f1CwQqAcwo80UEIJEjc5gVQUSSx5ohQ9GSrr12
    
    # Enable S3 v4 signature APIs
    signature_v2 = False

## Commands

To make a bucket

    s3cmd mb s3://mybucket

To copy an object to bucket

    s3cmd put newfile s3://testbucket

To copy an object to local system

    s3cmd get s3://testbucket/newfile

To sync local file/directory to a bucket

    s3cmd sync newdemo s3://testbucket

To sync bucket or object with local filesystem

    s3cmd sync  s3://testbucket otherlocalbucket

To list buckets

    s3cmd ls s3://

To list contents inside bucket

    s3cmd ls s3://testbucket/

To delete an object from bucket

    s3cmd del s3://testbucket/newfile

To delete a bucket

    s3cmd rb s3://mybucket

NOTE:
The complete usage guide for S3cmd is available [here](http://s3tools.org/usage).

This page is partially based on the s3cmd documetation for [Minio](https://docs.minio.io/docs/s3cmd-with-minio)


