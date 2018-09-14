The following table lists the features against the supported S3 clients and what features work

| Client | Create<br/>Bucket | List<br/>Buckets | Delete<br/>Buckets | Create<br/>Object | List<br/>Objects | Get<br/>Object | Delete<br/>Object |
| :--- | :--: | :--: | :--: | :--: | :--: | :--: | :--: |
| [[Minio mc\|Minio]] | Yes | Yes | N/A | Yes | Yes | Yes | Yes |
| [[AWS cli\|AWScli]] | Fail | Yes | Yes | Fail | Yes | Yes | Yes |
| [[s3cmd\|S3cmd]] | Yes | 2.0.2 | Yes | 2.0.2<br/>if --disable-multipart<br/>is used | 2.0.2 | Yes | Yes |

Here:
* Yes means the feature is supported
* No means the feature is not supported by us for this client
* N/A means the client does not support this feature
* Version number means the feature is supported from a specific version of the client & is most likely not working before that version
* Fail means the client fails for some reason
* Blank means it's not supported or not yet been tested