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

Once the Black Duck installation process is complete (it may take several minutes), you can then launch the Black Duck Web UI and make other configuration changes as necessary.

#### Launching the Black Duck Web UI

To launch the Black Duck Web UI, point your web browser to the IP address of the Black Duck webserver.

_On OpenShift_

To find the Web UI address, use the following command:
```
oc get routes -n synopsys-operator
```

The Web UI's address will appear in the returned list. For example, see the **HOST/PORT** field in the following sample output:
```
NAME                HOST/PORT                                      PATH      SERVICES            PORT                   TERMINATION   WILDCARD
synopsys-operator   synopsys-operator-myns.192.168.99.100.nip.io             synopsys-operator   synopsys-operator-ui                 None
```

Note: The Web UI will be accessible only from within the cluster. To make the UI accessible outside the cluster, you can use a cluster operation like port forwarding or exposing a service. Contact your cluster administrator for guidance.

_On Kubernetes_

If you have a load balancer configured in the cluster, then you can run the following command:
```
kubectl get service -n synopsys-operator
```
This will give the external IP address of the Console UI.

If you don't have a load balancer configured in the cluster, then you must expose it through a Port Forward.  To do this, first, get the Operator's pod name using the following command:
```
kubectl get pods -n synopsys-operator
```

Once you have the pod name, create the port forward with the following command:
```
kubectl port-forward <OPERATOR_POD_NAME> 3001:3000 -n synopsys-operator
```

#### Exposing Services Outside the Cluster

For Kubernetes users, the web UI will be accessible only from within the cluster. To make the UI accessible outside the cluster, you can use a cluster operation like port forwarding or exposing a service. Contact your cluster administrator for guidance.

#### Other Configuration Tasks

For guidance on configuration tasks after the Black Duck installation is complete, see the topics under "Configuration" in the sidebar on the right.

## Deleting and Upgrading Black Duck Servers

#### Deleting a Black Duck Server

To delete a Black Duck server, you can either simply press the "Delete" button on the Synopsys Operator Console UI , or you can issue a `kubectl delete hubs, <hub name>` command from the command line.  See the [[Usage Guide]] for details).

#### Upgrading a Black Duck Server

To upgrade a Black Duck Server there are three steps:
1) Ensure that the Black Duck Server has database backups enabled
2) Delete the Black Duck Server
3) Create a new Black Duck Server with the same name as the old server

By giving the new server the same name as the old one, the Synopsys Operator will ensure that the database from the old server is imported into the new server.

