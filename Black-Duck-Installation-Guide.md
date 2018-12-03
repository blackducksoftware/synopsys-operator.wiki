## Introduction

This page describes how to install a **Black Duck** server instance (formerly called the "Hub") using **[Synopsys Operator](https://github.com/blackducksoftware/synopsys-operator/wiki)**. These instructions cover Black Duck installations on both Kubernetes and Red Hat OpenShift.

## Prerequisites

If you do not already have Synopsys Operator installed, go to the [[Synopsys Operator Installation Guide]] and follow the instructions to install it, then proceed with the Black Duck installation steps.

For a full list of Black Duck requirements (supported cluster types and versions, Docker versions, etc.), see the official Black Duck installation documentation [here](https://github.com/blackducksoftware/hub/tree/master/docs/en_US).

## Now, install a Black Duck worker instance

emphemeral hubs:
 Make sure to set `hubType: worker`, so that OpsSight is made aware of this instance as a scanning target.

## Maintenance mode: Installing more Black Duck instances over time.

Your Black Duck instance will run out of capacity (soon if you have a large cluster)!  You'll want to continue monitoring your instance, and spinning new ones up over time.  You can work with Black Duck support to come up with an automation solution or do planning around how often you should create new instances / delete old instances to save cluster resources.

In a typical production data center you may see containers being revved at a fast rate, so oftentimes having lots of instances that are continually 'rolled over' will give you a tight SLA you can rely on for being able to rapidly detect vulnerabilities and triage them.



### Ephemeral Black Duck Instance

This page describes how to get up and running quickly with OpsSight. Although these instructions are best suited for creating an evaluation/testing deployment of OpsSight, OpsSight deployed in the manner described below could be modified over time to function in a production environment.

To deploy OpsSight, you must install three components: The Black Duck Operator, the OpsSight Connector, and one or more Black Duck instances (the quick start instructions below will create one Black Duck instance). Once these are are installed, you can customize your OpsSight configuration to suit your needs.


Now create a Black Duck instance:
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.x/examples/hub_no_backup.yaml
```
## Post-installation Configuration

### Fine tune the way you deploy Black Duck

Black Duck can be deployed [using different proxy or certificate settings](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-Post-Installation).  These can easily be set up before or after you install your Black Duck instance, whether or not it has started scanning data.

### Setting up permanent Black Duck instances

If you prefer to use persistent Black Duck instances for your data, follow the directions at [Making Hubs Persistent](https://github.com/blackducksoftware/opssight-connector/wiki/2.1.0-Making-Black-Duck-Instances-Persistent) page to create new Black Duck instances.  When you're done setting up Black Duck storage support, you can delete your existing ephemeral Black Duck instances and all your data will be rescanned and backed up in a durable fashion.

As your Black Duck instances fill up with data over time, you can continue creating new ones or delete old ones and recreate them. OpsSight will do the "right thing" and figure out what needs to be rescanned if you lose data.




# Prerequisites

- The ability to provision a Linux cloud or compute infrastructure that runs Docker containers and has at least an allocatable 32GB of memory and 16 cores

- The ability to expose the Hub so that it can be connected to from your OpsSight cluster

- The ability to connect to the Black Duck KB (KnowledgeBase) and registration servers (this may require an external internet proxy for air-gapped data centers)

# Installation of the Hub

OpsSight comes bundled with Hub orchestration YAML files, which come from https://github.com/blackducksoftware/hub with customizations for OpsSight's higher memory and CPU requirements.

This repository contains a README.md file in your `install/hub/` directory. It contains concise directions to quickly get up and running with the Hub.


# Installing Black Duck

You simply can create a Black Duck instance like any other Kubernetes object in your cluster with kubectl create -f .

## Example 1: Create an ephemeral Black Duck instance for prototyping.

Below is an example CRD yaml file for a new, ephemeral Black Duck instance.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
spec:
  namespace: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
  backupSupport: "No" # Required, possible values are 'Yes', 'No'
  certificateName: default # Required, possible values are 'default', 'manual' or other hub names
  dbPrototype: "empty" # Required, possible values are empty or other hub names
  dockerRegistry: docker.io # Required
  dockerRepo: blackducksoftware # Required
  hubVersion: 5.0.0 # Required
  flavor: small # Required, possible values are 'small', 'medium', 'large' or 'opssight'
  hubType: worker # Required, possible values are 'master' or 'worker'
  #environs: # Optional, if any environment variables to be added/modified in the hub-config configMap
  #- key: "XXXXXXX"
  #  value: "XXXXXXX"
  # possible key's for environment variables are
  # PUBLIC_HUB_WEBSERVER_HOST
  # PUBLIC_HUB_WEBSERVER_PORT
  # HUB_WEBSERVER_PORT
  # IPV4_ONLY
  # HUB_PROXY_NON_PROXY_HOSTS
  # HUB_KB_HOST
  # HUB_PROXY_HOST
  # HUB_PROXY_PORT
  # HUB_PROXY_SCHEME
```


## Example 2: Create a production instance which writes its data to an NFS source periodically for restoration.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
spec:
  namespace: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
  backupSupport: "Yes" # Required, possible values are 'Yes', 'No'
  backupInterval: "1" # Required only if the Backup support is 'Yes'. It should be integer value
  backupUnit: Minute(s) # Required only if the Backup support is 'Yes'. Possible values are 'Minute(s)', 'Hour(s)', 'Day(s)', 'Week(s)'
  certificateName: default # Required, possible values are 'default', 'manual' or other hub names
  certificate: "" # Required if certificate name is manual
  certificateKey: "" # Required if certificate name is manual
  dbPrototype: "empty" # Required, possible values are empty or other hub names
  dockerRegistry: docker.io # Required
  dockerRepo: blackducksoftware # Required
  hubVersion: 5.0.0 # Required
  flavor: small # Required, possible values are 'small', 'medium', 'large' or 'opssight'
  nfsServer: <<NFS Server>> # Required only if either 'Clone' hub is enabled or 'Backup Support' is enabled with auto provision disabled in storage classes
  pvcClaimSize: 10Gi # Required if the Backup is enabled
  pvcStorageClass: none # Required only if either 'Clone' hub is enabled or 'Backup Support' is enabled. possible values are 'none' if you want to disable auto provision or the name of the storage class in the cluster
  scanType: Custom # Required, if the Backup is enabled. possible values are Artifacts, Images or Custom
  hubType: worker # Required, possible values are 'master' or 'worker'
  #environs: # Optional, if any environment variables to be added/modified in the hub-config configMap
  #- key: "XXXXXXX"
  #  value: "XXXXXXX"
  # possible key's for environment variables are
  # PUBLIC_HUB_WEBSERVER_HOST
  # PUBLIC_HUB_WEBSERVER_PORT
  # HUB_WEBSERVER_PORT
  # IPV4_ONLY
  # HUB_PROXY_NON_PROXY_HOSTS
  # HUB_KB_HOST
  # HUB_PROXY_HOST
  # HUB_PROXY_PORT
  # HUB_PROXY_SCHEME
```

## Example 3: Provision an instance with dynamically provisioned storage, no backups.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test
spec:
  namespace: hub-test
  backupInterval: "24"
  backupSupport: "Yes"
  backupUnit: Hour(s)
  certificate: ""
  certificateKey: ""
  certificateName: default
  dbPrototype: "empty"
  dockerRegistry: docker.io
  dockerRepo: blackducksoftware
  hubVersion: 5.0.0
  flavor: small
  pvcClaimSize: 10Gi #
  pvcStorageClass: fast
  scanType: Custom
  hubType: worker
```

## Example 4: Create an OpsSight Installation

```
apiVersion: synopsys.com/v1
kind: OpsSight
metadata:
  clusterName: ""
  name: opssight-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.
spec:
  namespace: opssight-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hypens.

  internalRegistries: [] # Optional, add entries only if there are secured registries to be scanned. The format for adding the registry auth is
  #- Url: docker-registry
  #  User: unused
  #  Password: $$$$$
  annotationIntervalSeconds: 30 # Annotation interval in seconds
  dumpIntervalMinutes: 30 # Dump interval in minutes
  hubUser: sysadmin # Black Duck user to login as
  hubPort: 443 # Port to expose for Black Duck service
  hubClientTimeoutPerceptorMilliseconds: 100000 # Hub client timeout in seconds for opssight-core
  hubClientTimeoutScannerSeconds: 600 # Hub client timeout in seconds for opssight-scanner
  concurrentScanLimit: 2 # Max number of concurrent scans per hub
  totalScanLimit: 1000 # Max total number of scans per hub

  # CONTAINER PULL CONFIG
  # These are for defining docker registry and image location and versions
  registry: docker.io # Docker registry to use
  imagePath: blackducksoftware # Docker repository to use
  defaultVersion: "2.1.0-RC" # Required, possible values are OpsSight release versions

  imagePerceiver: false # Enable if using OpenShift (not needed in Kubernetes); default false
  podPerceiver: true  # Enable if there are Pods that need to be scanned; default true
  metrics: true  # Enable for prometheus metrics; default true

  #namespaceFilter: "" # Add the name of the specific namespace to be scanned. By default it will scan all namespaces

  # CPU and memory configurations
  # Should be passed like: e.g. "300m"
  defaultCpu: 300m # CPU configuration for all OpsSight containers
  # Should be passed like: e.g "1300Mi"
  defaultMem: 1300Mi # Memory configuration for all OpsSight containers

  # Log level
  logLevel: info # Log level to use (info, debug, etc.)

  # Environment Variables
  hubuserPasswordEnvVar: PCP_HUBUSERPASSWORD # Default Black Duck password to use

  # Configuration secret
  secretName: blackduck-secret # OpsSight configuration secret
```


More data:


#### Option 2) Learn about OpsSight by deploying it right now, and iterate your deployment into production.so you can evaluate the product and how it fits in with your production needs, and how you need to evolve your configuration.


Just do a few simple replacements to the commands below (i.e. swap out "openshift" with "kube" if your running kubernetes, replace the registration key with your hub registration key), and your off to the races with *the blackduck operator* as well as *the opssight connector*.  Note these directions can also be used to run the *blackduck operator* without running the connector product.
 
```
git clone -b release-2.1.0 --single-branch https://github.com/blackducksoftware/opssight-connector.git
cd opssight-connector/install/openshift
./install.sh blackduck-operator my-blackduck-reg-key 2.1.0
```
After the operator is installed, you can create an opssight installation:
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-
2.1.0/examples/opssight_with_min_parameter.yaml
```
And then, create a blackduck instance:
```
kubectl create -f https://github.com/blackducksoftware/opssight-connector/blob/release-2.1.0/examples/hub_no_backup.yaml
```

or 

```
$: oc login https://<your-openshift-cluster>
 
$: git clone -b release-2.1.x --single-branch https://github.com/blackducksoftware/opssight-connector.git
 
$: cd opssight-connector/install/openshift
 
$: install.sh blackduck-operator <your-blackduck-license> 2.1.0
     
$: oc create -f ../../examples/hub_no_backup.yaml
 
$: oc create -f ../../examples/opssight_with_min_parameter.yaml
```
