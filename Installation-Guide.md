## Introduction

This document describes how to install the Synopsys Operator. Once installed in your Kubernetes or OpenShift cluster, it can be used to manage various Synopsys software offerings, including Black Duck, OpsSight Connector, and Black Duck Alert.

## Prerequisites

Synopsys Operator supports Kubernetes and OpenShift. See the [[Release Notes]] for which versions are supported.

It is required that either `kubectl` or `oc` be set up and configured properly.

The user running the installation must be able to create service accounts with in-cluster API RBAC capabilities, and launch pods within them.  Specifically, Synopsys Operator assumes access to OADM (for OpenShift users) or the ability to define RBAC objects (for Kubernetes users).  

Synopsys Operator will attempt to detect your cluster type and bootstrap all necessary components as needed.

## Installation Steps

 - Clone this repo

```
git clone git@github.com:blackducksoftware/synopsys-operator.git
cd synopsys-operator
```

```
git clone -b release-2.1.x --single-branch https://github.com/blackducksoftware/opssight-connector.git
cd opssight-connector/install/<kube or openshift>
./install.sh blackduck-operator <my-blackduck-reg-key> 2.1.0
```


### Kubernetes

 - find the deploy script

```
cd install/kube
```

 - run the script

```
./install.sh my-favorite-namespace <your_favorite_hub_registration_key> master
```
