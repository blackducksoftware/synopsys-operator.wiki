## Introduction

This document describes how to install the Synopsys Operator. Once installed in your Kubernetes or OpenShift cluster, it can be used to deploy and manage various Synopsys software offerings, including Black Duck, OpsSight Connector, and Black Duck Alert. Synopsys Operator will attempt to detect your cluster type and bootstrap all necessary components as needed.

## Prerequisites

Synopsys Operator supports Kubernetes and OpenShift. See the [[Release Notes]] for which versions are supported.

It is required that either `kubectl` or `oc` be set up and configured properly.

The user running the installation must be able to create service accounts with in-cluster API RBAC capabilities, and launch pods within them.  Specifically, Synopsys Operator assumes access to OADM (for OpenShift users) or the ability to define RBAC objects (for Kubernetes users).

## Pre-Installation Steps

* Download the release artifacts:
  ```
  wget https://github.com/blackducksoftware/synopsys-operator/archive/2019.01.0.tar.gz
  ```
  If you would like to download a different version, substitute the appropriate version in the filename, above.

* Uncompress and un-tar the downloaded file:
  ```
  gunzip 2019.01.0.tar.gz
  tar -xvf 2019.01.0.tar
  ```

* cd to the directory that corresponds to your cluster type:
  ```
  cd synopsys-operator-2019.01.0/install/<kube|openshift>
  ```

You are now ready to begin the installation. To run a quick install with the default values, go to the **Quick Install** section. To customize your installation, go to the **Custom Installation** section. Note that regardless of which installation method you choose, you must provide your Black Duck registration key.

## Quick Install

This installs the Synopsys Operator with all the default values. It pulls its images from Docker Hub, uses default passwords, and installs into a namespace called "synopsys-operator". For a custom install, see the "Custom Installation" section.

Run the install command with the following syntax:
  ```
  ./install.sh --blackduck-registration-key <registration key>
  ```
You can now proceed to the "Next Steps" section.

## Custom Installation

This section describes the custom configurations you can make to the Synopsys Operator installation. To see the full list of configurable options, run:
  ```
  ./install.sh --help
  ```

#### Changing passwords

If you would like to change the Black Duck passwords from their default values, do the following:
  * Go into the common directory:
  ```
  cd ../common
  ```
  * Open the `secret.json` file and modify the values as you see fit, using base64 encoding.

#### Installing into a custom namespace

By default, the Synopsys Operator will install into a namespace called "synopsys-operator".  To specify a different namespace, provide the following argument to the install script: 
  ```
  --namespace <my namespace>
  ```

#### Installing from a Secure Registry

By default, the Synopsys Operator will attempt to pull installation images from docker.io ([Docker Hub](https://hub.docker.com/)). If you would like to pull from another location, follow these preliminary steps:

  * If you wish to install from the Red Hat Container catalog, please see the [[Red Hat Container Catalog Integration]] page for special considerations.
  * If you wish to pull images from a secure registry of your choosing, then you must first download the images and push them into your registry. For help with this, see [[Pushing Operator Images to a Secure Registry]].
  * If using a secure registry (either Red Hat or something else), before running the Operator installer, you must log in using the [[Secure Registry Login]] instructions.

When you run the Operator installer, there are two parameters you must provide:

_Image Name_
```
--image <image name>
```
This is the name of the image in the secure registry.  By default, the value is:
```
docker.io/blackducksoftware/synopsys-operator:2019.01.0
```
At the very least, you would need to replace the "docker.io" registry with appropriate name and location of the Synopsys Operator image. For example, if you are installing from the Red Hat Container Catalog, use an image name of the form:
```
registry.connect.redhat.com/blackducksoftware/blackduck-operator:2019.01.0
```

_Docker Config_
```
--docker-config <file path>
```
This is the full filename to the configuration file that contains your Docker authentication configuration information.  If you followed the [[Secure Registry Login]] steps, then you must set this value to be the path to the Docker config.json file.

#### Running the Custom Installation

You can now initiate your custom installation with the following command:
```
./install.sh --blackduck-registration-key <arg> --namespace <arg> --image <arg> --docker-config <arg> 
```

**Note:** During the Synopsys Operator installation: 
  * A generic file-based secret will be created using the Docker configuration file (which contains the secure registry credentials). 
  * The above secret will be linked to the ```synopsys-operator``` and ```default``` service accounts. 
  * The linking of secret to the service accounts gives the pod the ability to download images from the secure registry.

## Using Synopsys Operator

At this point, Synopsys Operator should be installed and running.  To verify that the Synopsys Operator installation completed correctly, you can run the following command:

```
kubectl get hubs
```
If you receive "No resources found", then the installation completed successfully, and you can start using Synopsys Operator to manage Synopsys software in your cluster.

See the [[Usage Guide]] to learn how to use Synopsys Operator.

## Deleting and Upgrading Synopsys Operator

#### Deleting Synopsys Operator

To delete Synopsys Operator, it is best to run the "cleanup.sh" script that is contained in the Synopsys Operator installation bundle you previously downloaded.  To find the script, change directories with the command:
  ```
  cd synopsys-operator-2019.01./install/<kube|openshift>
  ```
You must provide the namespace where Synopsys Operator is installed. This script will delete all the namespace, CRDs, cluster roles, etc, that are associated with Operator.

Note: The Black Duck instances you installed with the Synopsys Operator will **not** be deleted when Operator is deleted.

#### Upgrading Synopsys Operator

To upgrade Synopsys Operator, it is best to run the "upgrade.sh" script that is contained in the Synopsys Operator installation bundle you previously downloaded.  To find the script, change directories with the command:
  ```
  cd synopsys-operator-2019.01.0/install/<kube|openshift>
  ```

**Note: If you are upgrading from 2018.12.0 Synopsys Operator, please contact customer support (opssight-info@synopsys.com). An upgrade of Black Duck itself will also be required, and special steps will be required to ensure proper migration of the Black Duck database.**