## Introduction

This page describes a few special steps required to install Synopsys software from a secure registry.

## Secure Registry Login

The Red Hat Connect Partner Registry (registry.connect.redhat.com) does not accept the auto-generated dockercfg secret type. A generic file-based secret must be created using the generated file from a docker login command.

* Docker login to the Red Hat Customer Portal (Container Registry)
  ```
  docker login -u <RED_HAT_CUSTOMER_PORTAL_USER_ID> registry.connect.redhat.com
  ```

* The above command will prompt for the password. Provide the password and hit enter and make sure that a "Login Succeeded" message displays in the console.

Once the Docker login is successful, the "registry.connect.redhat.com" Docker registry will be added to the Docker configuration. You can verify this by opening the ".docker/config.json" file, which should exist your user directory.
  ```
  {
        "auths": {
                "registry.connect.redhat.com": {
                        "auth": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                }
        }
  }
  ```

