s3fs allows Linux and Mac OS X to mount an S3 bucket via FUSE. s3fs preserves the native object format for files, allowing use of other tools like s3cmd.

# Installation

Follow the instructions at https://github.com/s3fs-fuse/s3fs-fuse although all I did was install it via apt-get.

# Configuration

As per the [s3fs examples](https://github.com/s3fs-fuse/s3fs-fuse#examples) create the permissions config.

# Mounting a bucket as a directory

Here the permission config is stored as ~/.passwd-s3fs

```
mkdir mybucket
s3fs bucket $(pwd)/mybucket -o passwd_file=~/.passwd-s3fs -o url=http://objectstore -o use_path_request_style
```

where:
* bucket is the bucket name
* mybucket is the directory name
* objectstore is the hostname (and port if needed) of your objectstore instance.
* `-o use_path_request_style` is required as we don't support virtual hosts per bucket.

Note: s3fs seems to only lookup ipv4 addresses so if you're objectstore is on an IPv6 only address you'll have to set the url with the IP address, e.g. `o url=http://[2001:db8::cafe:babe]`

