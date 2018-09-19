This is the todo list:
* When listing objects in a bucket implement [pagination, max keys etc](https://docs.aws.amazon.com/AmazonS3/latest/API/v2-RESTBucketGET.html)
* Add authentication, currently access is entirely public
* Add ACL control to restrict access to buckets or objects to individual users
* Add event notification using RabbitMQ similar to how [Minio](https://github.com/minio/minio) does it
