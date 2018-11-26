## Preconditions

 - have `kubectl` or `oc` set up and configured

# Tested Cluster Versions

Protoform has been run against the following clusters:

- Kubernetes 1.9.1 and 1.10
- Openshift Origin 3.6, 3.7, 3.9, 3.10

# Prerequisites

The user running the installation should be able to create service accounts with in-cluster API RBAC capabilities, and launch pods within them.  Specifically, protoform assumes access to oadm (for openshift users) or the ability to define RBAC objects (for kubernetes users).  

Protoform will attempt to detect your cluster type, and bootstrap all necessary components as needed.  This is done via environment variables, but the implementation is highly fluid right now, and we are leaning towards command line options once basic hardening of the core functionality is done.



## Steps

 - Clone this repo

```
git clone git@github.com:blackducksoftware/synopsys-operator.git
cd synopsys-operator
```

# Installing the Synopsys Operator

The Synopsys Operator is part o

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
