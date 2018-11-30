## Introduction

This document describes how to install the Synopsys Operator. Once installed in your Kubernetes or OpenShift cluster, it can be used to deploy and manage various Synopsys software offerings, including Black Duck, OpsSight Connector, and Black Duck Alert.

## Prerequisites

Synopsys Operator supports Kubernetes and OpenShift. See the [[Release Notes]] for which versions are supported.

It is required that either `kubectl` or `oc` be set up and configured properly.

The user running the installation must be able to create service accounts with in-cluster API RBAC capabilities, and launch pods within them.  Specifically, Synopsys Operator assumes access to OADM (for OpenShift users) or the ability to define RBAC objects (for Kubernetes users).  

Synopsys Operator will attempt to detect your cluster type and bootstrap all necessary components as needed.

## Pre-installation Steps

By default, the Synopsys Operator will attempt to pull installation images from docker.io ([Docker Hub](https://hub.docker.com/)).

If you wish to install from the Red Hat Container catalog, please see the [[Red Hat Container Catalog Integration]] page for special considerations.

If you wish to pull images from a secure registry of your choosing, then you must first download the images and push them into your registry. For help with this, see [[Using a Secure Registry]].

## Installation Steps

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

* Customize your installation with the following steps:

  * Go into the common directory:
  ```
  cd 2018.12.0/synopsys-operator/install/common
  ```
  
  * If you would like to change the Black Duck passwords from their default values (optional), go into the secret.json file and modify the values as you see fit, using base64 encoding.

  * Add your Black Duck registration key to the default-values.json file.

  * If you intend to pull Synopsys images from a registry other than Docker Hub, you must edit the "Image" field in the default-values.json file. Replace the "docker.io" registry with appropriate name and location of the Synopsys Operator Image. For example, if you are installing from the Red Hat Container Catalog, replace "docker.io" with "registry.connect.redhat.com".

  * If you pulling from a _secure_ registry, you must edit the "DockerConfigPath" to point to the configuration file that contains your Docker authentication configuration information.  If you followed the [[Red Hat Container Catalog Integration]] steps, then you must set the DockerConfigPath to be the path to the Docker config.json file.

laala

* Now begin the installation:

  * cd to the directory that corresponds to your cluster type:
  ```
  cd ../<kube|openshift>
  ```
  * Run the installation script:
  ```
  ./install.sh
  ```


  **Note:** 
  During the Synopsys Operator installation: 
  * A generic file-based secret will be created using the Docker configuration file (which contains the Red Hat Container registry credentials). 
  * The above secret will be linked to the ```blackduck-operator``` and ```default``` service accounts. 
  * The linking of secret to service accounts gives the pod the ability to download the RHCC images.

At this point, Synopsys Operator should be installed and running.  See the [[Usage Guide]] to learn how to use Synopsys Operator.