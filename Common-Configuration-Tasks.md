## Introduction

There are several tasks you might want to complete to maintain your Black Duck installation after it is set up or refine it into a more production-grade system.

## Secrets and passwords

All secrets and passwords are created for you by the Synopsys Operator.  You can view them by running
`kubectl get secrets -n <black-duck-namespace>`
on any Black Duck instance that you have created and modify one with
'kubectl edit secret <name-of-secret> -n <black-duck-namespace>'

The only secrets that you typically want to modify will be the webserver certificate and key, if you want to use custom certs for accessing Black Duck.

## Modifying the default login password

After setting up Black Duck:
- you may want to modify the default password.
- you may also want to expose your Black Duck UI to the external world.

If doing the latter, you should do the former for security purposes.

After installing the Black Duck operator, you can modify the default Black Duck and postgres passwords used for newly created worker-type Black Duck instances by editing the `blackduck-secret` secret in the namespace where the Black Duck operator is running. Note that the passwords are encoded in base64 and thus if you change any of the passwords, you must be sure to provide the new passwords in base64 encoding. Newly created Black Duck instances will use these credentials. If you want already-existing Black Duck instances to use your new credentials, you will have to restart the affected Black Duck pods (authentication and/or postgres, depending on which passwords you changed).  

Old instances that use leverage default federation automation should either get their passwords updated manually (by you), or else, they wont be able to participate in the federation features of OpsSight 2.1.0. Note that in OpsSight 2.1.0 there aren't a significant amount of federation features, so this is not a huge issue.  However, in future (3.0) OpsSight releases, federation of the Black Duck product will be an increasingly important feature in OpsSight.

## Proxies and other environment variables

If you need to configure Black Duck with external proxies (i.e. you need to access Black Duck's *registration* or *knowledge base* services on the external internet), then you can inject any environment variables by adding them to a CRD before creating a new Black Duck instance.

Example:

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test
spec:
  namespace: hub-test
  backupSupport: "No" # Required, possible values are 'Yes', 'No'
  ...
  flavor: small
  hubType: worker
  environs:
  - key: HUB_PROXY_SCHEME
    value: http
  - key: HUB_PROXY_HOST
    value: my.company.com
  - key: HUB_PROXY_PORT
    value: 8080
```
