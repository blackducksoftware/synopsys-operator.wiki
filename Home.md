## Introduction

Synopsys Operator is a cloud-native administration utility for Synopsys software. Synopsys Operator assists in the deployment and management of Synopsys software in cloud-native environments (i.e., Kubernetes and OpenShift).

Once the Operator is installed, you can leverage it to easily deploy and manage Synopsys software like Black Duck, OpsSight Connector, and Black Duck Alert.

## Background

The *Black Duck Operator*, which was introduced in OpsSight 2.1.0, assists in the deployment and management of Black Duck software in cloud-native environments.

The Black Duck Operator is a [Kubernetes Operator](https://coreos.com/blog/introducing-operators.html), which is an application-specific controller that extends the Kubernetes API to create, configure, and manage instances of complex stateful applications on behalf of a Kubernetes user.

The Black Duck Operator leverages CRDs, or [Custom Resource Definitions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/).  A CRD is an extension of the Kubernetes API, and defines a set of **custom objects** that allows you to access and manipulate structured data via the Kubernetes API. The Black Duck Operator listens for events triggered by changes to these custom objects, and then modifies the cluster accordingly.

Operators are designed to bring a cluster into a desired state; the Black Duck Operator is designed to ensure that a Black Duck deployment in a cluster is healthy and operational.  The Black Duck Operator can be used to deploy Black Duck servers, the OpsSight Connector, and other components - like Black Duck Alert.

Because the Black Duck Operator uses CRDs, it makes Black Duck objects "first-class citizens" in your cluster. After installing the Black Duck Operator, you can access Back Duck objects in your cluster with the same commands you would to access other cluster primitives, for example:

kubectl get blackducks
kubectl get opssights

(Replace 'kubectl' with 'oc' if using OpenShift.)

The Black Duck Operator runs as a single container in your cluster.

## Installing the Black Duck Operator

To learn how to install the Black Duck Operator, go to [[Black Duck Operator Installation]].

