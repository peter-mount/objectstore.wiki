Currently authentication is limited to manually creating entries in a config.yaml file
and then pass that to the objectstore using the `-config` command line argument:

```
objectstore -config config.yaml
```

# Example config.yaml

```
# This is an example config file for objectstore.
# You don't need to use this if you are running the store unauthenticated
# but you will need it if you want to lock down the server.

# Authentication
auth:
  # If uncommented allow full anonymous access.
  #anonymousAccess: true
  # Uncomment to disable the old V2 signatures
  #disableV2: true
  # Uncomment to disable the new V4 signatures
  #disableV4: true
  # Enable debugging of auth
  #debug: true

# The root user - this user can do anything on the server
rootUser:
  # The API access & secret keys
  accessKey: "BKIKJAA5BMMU2RHO6IBB"
  secretKey: "V7f1CwQqAcwo80UEIJEjc5gVQUSSx5ohQ9GSrr12"
  arn: "arn:aws:iam::123456789012:"

# This is a map of individual users who can have separate permissions assigned
# to them.
#
# It is a map of accessKey and then the user object.
# Note: Don't set the accessKey in the user entry, it will be replaced by the
# key in the users map.
# Also using the root user here will do nothing.
users:
  # An example user
  #"BKIKJAA5BMMU2RHO6IBB":
  #  secretKey: "V7f1CwQqAcwo80UEIJEjc5gVQUSSx5ohQ9GSrr12"
```

# Auth section

This section controls the authentication mechanism. The default for all of these values is false, the list below describes what happens if they are set to true:
* anonymousAccess disable all authentication to the store. Anyone can do anything to the store.
* disableV2 disable V2 signatures
* disableV4 disable V4 signatures
* debug will write to the console debugging, useful if something fails to authenticate

# rootUser

This section defines the root user and is required if you want to lockdown the server:
* accessKey the access key 
* secretKey the secret key
* arn the Arn of the user - currently not used

# users

This section consists of a map of users keyed by the access key. Currently all this does is allow multiple accounts full access to the server.

Each key is the accessKey, the value is another map identical to the rootUser section except it doesn't have an accessKey entry, as that's already provided.