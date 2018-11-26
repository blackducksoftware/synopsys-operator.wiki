## Introduction

This document describes how to install the Synopsys Operator. Once installed in your Kubernetes or OpenShift cluster, it can be used to manage various Synopsys software offerings, including Black Duck, OpsSight Connector, and Black Duck Alert.

## Prerequisites

Synopsys Operator supports Kubernetes and OpenShift. See the [[Release Notes]] for which versions are supported.

It is required that either `kubectl` or `oc` be set up and configured properly.

The user running the installation must be able to create service accounts with in-cluster API RBAC capabilities, and launch pods within them.  Specifically, Synopsys Operator assumes access to OADM (for OpenShift users) or the ability to define RBAC objects (for Kubernetes users).  

Synopsys Operator will attempt to detect your cluster type and bootstrap all necessary components as needed.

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

* Next, cd to the directory that corresponds to your cluster type:
```
cd 2018.12.0/synopsys-operator/install/<kube|openshift>
```

* Run the installation script:
```
./install.sh <namespace name> <black_duck_registration_key>
```
