## Introduction

This document describes how to install the Synopsys Operator. Once installed in your Kubernetes or OpenShift cluster, it can be used to deploy and manage various Synopsys software offerings, including Black Duck, OpsSight Connector, and Black Duck Alert.

## Prerequisites

Synopsys Operator supports Kubernetes and OpenShift. See the [[Release Notes]] for which versions are supported.

It is required that either `kubectl` or `oc` be set up and configured properly.

The user running the installation must be able to create service accounts with in-cluster API RBAC capabilities, and launch pods within them.  Specifically, Synopsys Operator assumes access to OADM (for OpenShift users) or the ability to define RBAC objects (for Kubernetes users).  

Synopsys Operator will attempt to detect your cluster type and bootstrap all necessary components as needed.

## Installation Steps

* If you wish to install from the Red Hat Container catalog rather than Docker Hub (the default is Docker Hub), execute the [[Red Hat Container Catalog Special Install Instructions]]. (Most users will not need to do this.)

* Download the release artifacts:
  ```
  wget https://github.com/blackducksoftware/synopsys-operator/archive/2018.12.0.tar.gz
  ```
  If you would like to download a different version, substitute the appropriate version in the filename, above.

* Uncompress and un-tar the downloaded file:
  ```
  gunzip 2018.12.0.tar.gz
  tar -xvf 2018.12.0.tar
  ```

* If you would like to change the Black Duck passwords from their default values (optional), go into the secret.yaml file in the following directory:
  ```
  cd 2018.12.0/synopsys-operator/install/common
  ```
  and modify the values as you see fit, using base64 encoding.
 
* If you are installing from Docker Hub (this is the default), follow these steps:
    * cd to the directory that corresponds to your cluster type:
    ```
    cd 2018.12.0/synopsys-operator/install/<kube|openshift>
    ```
    * Run the installation script:
    ```
    ./install.sh <operator namespace name> <black_duck_registration_key>
    ```
  If you are installing from the Red Hat Container Catalog (not common), follow these steps:
    * cd to the secured-registry directory
    ```
    cd 2018.12.0/synopsys-operator/install/secured-registry
    ```
    * Run the installation script:
    ```
    ./install.sh --registration-key <black_duck_registration_key> --docker-config <docker_configuration>
    ```

    **Note:** 
    During the Black Duck Operator installation: 
    * Generic file-based secret will be created using the Docker configuration file (which contains the Red Hat Container registry credentials). 
    * The above secret will be linked to the ```blackduck-operator``` and ```default``` service accounts. 
    * The linking of secret to service accounts gives the pod the ability to download the RHCC images.

At this point, Synopsys Operator should be installed and running.  See the [[Usage Guide]] to learn how to use Synopsys Operator.