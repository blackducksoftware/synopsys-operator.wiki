## Introduction

There are several tasks you might want to complete to maintain your Black Duck installation after it is set up or refine it into a more production-grade system.

## Secrets and passwords

All secrets and passwords are created for you by the Synopsys Operator. On any Black Duck instance that you have created, you can view secrets by running:

`kubectl get secrets -n <black-duck-namespace>`

You can modify a secret with the command:

`kubectl edit secret <name-of-secret> -n <black-duck-namespace>`

The only secrets that you typically want to modify will be the webserver certificate and key, if you want to use custom certs for accessing Black Duck.

## Modifying the default login password

After setting up Black Duck:
- you may want to modify the default password.
- you may also want to expose your Black Duck UI to the external world.

If doing the latter, you should do the former for security purposes.

After installing the Synopsys operator, you can modify the default Black Duck and Postgres passwords used for newly created Black Duck instances by editing the `blackduck-secret` secret in the namespace where the Synopsys operator is running. Note that the passwords are encoded in base64 and thus if you change any of the passwords, you must be sure to provide the new passwords in base64 encoding. Newly created Black Duck instances will use these credentials. If you want already-existing Black Duck instances to use your new credentials, you will have to restart the affected Black Duck pods (authentication and/or postgres, depending on which passwords you changed).  