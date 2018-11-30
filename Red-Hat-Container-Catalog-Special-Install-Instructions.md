## Introduction

This page describes special steps required to install Synopsys software from the [Red Hat Container Catalog](https://access.redhat.com/containers/).

## Background

Synopsys images (Synopsys Operator and OpsSight Connector) are stored in docker.io ([Docker Hub](https://hub.docker.com/)), and by default, the Operator/OpsSight installation mechanisms will attempt to pull images from Docker Hub. 

These images are also stored in the [Red Hat Container Catalog](https://access.redhat.com/containers/), and you can optionally instruct the installation mechanism to pull from there.

Reasons for doing this would include:
* The Red Hat Container Catalog images are independently vetted by Red Hat as being a secure and trusted component of the Red Hat Enterprise Linux ecosystem
* These images are based on *RHEL* and scratch, rather than *centos* and scratch.

Follow the instructions below if you'd like to pull the images from the Red Hat Container Catalog.

## Special Installation Steps

The Red Hat Connect Partner Registry (registry.connect.redhat.com) does not accept the auto-generated dockercfg secret type. A generic file-based secret must be created using the generated file from a docker login command.

- Docker login to the Red Hat Customer Portal (Container Registry)
  ```
  docker login -u <<RED_HAT_CUSTOMER_PORTAL_USER_ID>> registry.connect.redhat.com
  ```

- The above command will prompt for the password. Provide the password and hit enter and make sure that a "Login Succeeded" message displays in the console.

  **Note**: Once the Docker login is successful, the "registry.connect.redhat.com" Docker registry will be added to the Docker configuration. You can verify this by opening the ".docker/config.json" file, which should exist your user directory.
  ```
  {
        "auths": {
                "registry.connect.redhat.com": {
                        "auth": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                }
        }
  }
  ```

Now that you have completed these steps, you can proceed with your Synopsys software installation.