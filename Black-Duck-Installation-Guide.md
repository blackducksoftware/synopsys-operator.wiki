## Introduction

This page describes how to install a **Black Duck** server instance (formerly called the "Hub") using **[Synopsys Operator](https://github.com/blackducksoftware/synopsys-operator/wiki)**. These instructions cover Black Duck installations on both Kubernetes and Red Hat OpenShift.

## Prerequisites

#### Synopsys Operator
If you do not already have Synopsys Operator installed, go to the [[Synopsys Operator Installation Guide]] and follow the instructions to install it, then proceed with the Black Duck installation steps.

#### Cluster Requirements
A Black Duck instance requires the following:

* The ability to provision a Linux cloud or compute infrastructure that runs Docker containers and has at least an allocatable 32GB of memory and 16 cores
* The ability to expose the Hub so that it can be connected to from outside your cluster
* The ability to connect to the Black Duck KB (KnowledgeBase) and registration servers (this may require an external internet proxy for air-gapped data centers)

For a full list of Black Duck requirements (supported cluster types and versions, Docker versions, etc.), see the official Black Duck installation documentation [here](https://github.com/blackducksoftware/hub/tree/master/docs/en_US).

## Installation Procedure

There are two ways to install Black Duck using Synopsys Operator:
* Using the Synopsys Operator Console UI
* Invoking `kubectl create -f` and passing in a Black Duck installation config file

Using the Console UI is easiest, and is the recommended approach. To learn how to install the Hub using the Console UI, see [[Installing Black Duck with the Console UI]].

If you'd prefer to create a config file and invoke kubectl/oc from the command line, see [[Installing Black Duck from the Command Line]].

## Post-installation Steps

