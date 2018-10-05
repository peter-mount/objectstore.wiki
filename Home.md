# objectstore

A prototype object store written in go using the S3 protocol using the [bbolt](https://github.com/etcd-io/bbolt) object database as the backend.

It is loosely based on [gofakes3](https://github.com/johannesboyne/gofakes3) by johannesboyne but converted to use both of my kernel & rest frameworks, making it not just standalone but embedable within other projects. It also stores objects differently to return the correct object sizes when listing them and to reduce the memory footprint when listing large objects.

## Supported features

* Create, list & delete buckets
* Create, list, retrieve & delete objects
* Docker container
* [[Event Notification]]
* [[Authentication]]

## Supported clients

The full list of supported clients an what they do support is now in the [[ClientSupport]] page

## ToDo
* Add authentication
* Add ACL control
* Add Event notification using RabbitMQ (similar to how [Minio](https://github.com/minio/minio) does)

## Similar notable projects
- https://github.com/johannesboyne/gofakes3 also written in Go & where I started this from
- https://github.com/minio/minio **not similar but powerfull ;-)**
- https://github.com/andrewgaul/s3proxy by @andrewgaul
