Minio Client (mc) provides a modern alternative to UNIX commands like ls, cat, cp, mirror, diff etc. It supports filesystems and Amazon S3 compatible cloud storage service (AWS Signature v2 and v4).

The latest version we've tested: 2018-09-10T23:39:12Z

# Documentation & download instructions
These are here: https://docs.minio.io/docs/minio-client-complete-guide

# Usage
## Config

Until we support authentication use the following:

    mc config host add objectstore http://127.0.0.1:8080 dummy BKIKJAA5BMMU2RHO6IBB V7f1CwQqAcwo80UEIJEjc5gVQUSSx5ohQ9GSrr12

Those are dummy keys but will allow mc to add your server to it, just replace objectstore with some meaningful name, 127.0.0.1 to the host & 8080 to the port running the server.

## Examples
### Create bucket
    mc mb objectstore/test

### Upload object
    mc cp HackSpaceMag01.pdf objectstore/test/HackSpaceMag01.pdf

### Download object
    mc cp objectstore/test/HackSpaceMag01.pdf HackSpaceMag01.pdf
