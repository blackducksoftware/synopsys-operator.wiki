## Introduction

Synopsys Operator makes it easy to deploy and manage Synopsys software like Black Duck, OpsSight Connector, and Black Duck Alert.

There are three major functions provided by Synopsys Operator:
* Software deployment/management using kubectl/oc
* Black Duck deployment/management using the Synopsys Operator Console UI
* Better OpsSight Connector / Black Duck Co-ordination

Each is described, below.

## Software Deployment/Management Using kubectl/oc

Kubernetes and OpenShift provide utilities called kubectl and oc, respectively, that allow for manipulation of cluster objects like nodes, pods, and namespaces. Synopsys Operator uses [Custom Resource Definitions](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) to create Synopsys-specific extensions to these utilities. For example, once Synopsys Operator is installed, you can use these utilities to create Black Duck instances, or, to check on their status.

A number of uses cases are given, below.

Note: In the examples, below, OpenShift users should replace "kubectl" with "oc".

#### Installing Synopsys Software



```
kubectl create -f ./examples/hub.json
kubectl create -f ./examples/opssight.yaml
kubectl create -f ./examples/alert.yaml

```

#### Managing Synopsys Software

kubectl get hubs
get opssights
get alerts

kubectl delete hub <hub name>


## Synopsys Operator Console UI


## Better OpsSight Connector / Black Duck Co-ordination

OpsSight Connector auto-detection of Black Duck servers + Distributed processing
 how if install multiple hubs, opssight will round-robin to them.