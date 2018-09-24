Event notification is where you can receive events via some message broker.

Currently only RabbitMQ is supported but others can be included at a future date.

## Configuration
The -event-config command line parameter allows you to provide a .yaml file defining what events are to be captured and where to submit them.

### RabbitMQ

To configure events to be sent to RabbitMQ you need to add a RabbitConfig element to the base of the event config yaml file. This element consists of an array of object which define the events to capture & where to send them.

Here we configure that all events are sent to the aws.event exchange on a specific RabbitMQ server:

```
RabbitConfig:
  -
    Id: Rabbit1
    Amqp: amqp://guest:guest@rabbit
    Exchange: aws.event
    Event: "*"
```

Event's can be filtered by type, for example Event can be "*" for all or "ObjectCreated:*" for all objects created (i.e. uploaded). Of the types in [AWS: Notification How To](https://docs.aws.amazon.com/AmazonS3/latest/dev/NotificationHowTo.html#notification-how-to-event-types-and-destinations) the following Event types are supported:
* ObjectCreated:Put
* ObjectCreated:Post
* ObjectCreated:CompleteMultipartUpload
* ObjectRemoved:Delete
Note: You can use "*" for all or for any component of the name, so "ObjectCreated:*" or "ObjectRemoved:*" are also valid.

#### Filtering
You can add filtering against the object name if required. Here we filter the object name to those who's keys begin with README:

```
RabbitConfig:
  -
    Id: Rabbit1
    Amqp: amqp://guest:guest@rabbit
    Exchange: aws.event
    Event: "*"
    Filter:
      S3Key:
        FilterRule:
          -
            Name: prefix
            Value: README
```

Alternatively issue an event for all .pdf files

```
RabbitConfig:
  -
    Id: Rabbit1
    Amqp: amqp://guest:guest@rabbit
    Exchange: aws.event
    Event: "*"
    Filter:
      S3Key:
        FilterRule:
          -
            Name: suffix
            Value: .pdf
```

You can include multiple filters as required, here we include all png images within an image directory:

```
RabbitConfig:
  -
    Id: Rabbit1
    Amqp: amqp://guest:guest@rabbit
    Exchange: aws.event
    Event: "*"
    Filter:
      S3Key:
        FilterRule:
          -
            Name: prefix
            Value: image/
          -
            Name: suffix
            Value: .png
```

This will work as the result of the filter is true only if all tests pass.

## Event message format

The message format is based on [AWS Notification Content Structure](https://docs.aws.amazon.com/AmazonS3/latest/dev/notification-content-structure.html) although you will only get one entry within the Records array.

This is an example of an Object being deleted:

```json
{
  "Records": [
    {
      "eventVersion": "2.0",
      "eventSource": "aws:s3",
      "Region": "md1-dh5",
      "eventTime": "2018-09-24T19:20:56.018Z",
      "eventName": "ObjectRemoved:Delete",
      "userIdentity": {
        "principalId": "AIDAJDPLRKLG7UEXAMPLE"
      },
      "requestParameters": null,
      "responseElements": null,
      "s3": {
        "s3SchemaVersion": "1.0",
        "configurationId": "",
        "bucket": {
          "Bucket": "test",
          "ownerIdentity": {
            "principalId": "A3NL1KOZZKExample"
          },
          "arn": "aws:aws:s3:::test"
        },
        "object": {
          "key": "README.md",
          "size": 852,
          "eTag": "a0620b2536f8d3e6d1e4b4e3b40cd9c7",
          "versionId": null,
          "sequencer": ""
        }
      }
    }
  ]
}
```
