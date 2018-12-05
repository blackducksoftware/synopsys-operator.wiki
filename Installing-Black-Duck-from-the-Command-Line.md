## Introduction

This page describes how to leverage Synopsys Operator to install Black Duck from the command line.

## Summary

As stated in the Synopsys Operator [[Usage Guide]], the general command to install Synopsys software with Synopsys Operator is:
```
kubectl create -f <config_file_name>
```
Where the config_file_name is the name of a JSON or YML file containing the Black Duck Configuration parameters.

Because the number of configurable parameters is large, a number of example config files are given in the Synopsys Operator installation bundle to simplify the process. See the "Using Example Files" section for details. To further customize a Black Duck installation, see the "Advanced Installation Options" section.

## Using Example Files

In Synopsys Operator's `synopsys-operator-2018.12.0/examples` directory (see the [[Synopsys Operator Installation Guide]] to install Operator if you haven't already), there are three files that can be used to quickly create Black Duck deployments.  These files are especially useful when creating ephemeral installations for demonstrations, evaluations, proof-of-concepts, and testing.

#### hub_no_backup.json

This file creates a Black Duck installation with the following characteristics:
* Black Duck version 2018.11.0
* images pulled from Docker Hub
* small deployment
* no backups configured
* no persistent volume claims, proxies, or certificates
* no pre-populated database
* IPv6 support required

This is the most basic Black Duck deployment. This would be suitable only for a non-production environment. Note that because there are no persistent volumes, the Black Duck database will use "emptyDir" for data storage, which is not guaranteed to persist across node restarts.

#### hub_backup.json

This file creates a Black Duck installation the same as "hub_no_backup.json", except that backups are configured.  This means that every 30 minutes, the Black Duck Postgres database will be backed up to an NFS server. This provides protection against data loss if the Black Duck database container dies. It also makes it easy to clone this data when deploying a new Black Duck instance.

**IMPORTANT NOTE**: Before using this example config file, you must replace "\<\<NFS SERVER\>\>" with the IP address of your NFS server.

#### hub_ipv6_disabled.json

This file creates a Black Duck installation the same as "hub_no_backup.json", except that this Black Duck deployment can operate properly in environments where IPv6 is disabled.

## Advanced Installation Options

TBD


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

## Proxies and other environment variables

If you need to configure Black Duck with external proxies (i.e. you need to access Black Duck's *registration* or *knowledge base* services on the external internet), then you can inject any environment variables by adding them to a CRD before creating a new Black Duck instance.

Example:

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test
spec:
  namespace: hub-test
  backupSupport: "No" # Required, possible values are 'Yes', 'No'
  ...
  flavor: small
  hubType: worker
  environs:
  - key: HUB_PROXY_SCHEME
    value: http
  - key: HUB_PROXY_HOST
    value: my.company.com
  - key: HUB_PROXY_PORT
    value: 8080
```

## Black Duck images can't be pulled

To manage this, you'll need to get the list of all Black Duck images in your deployment, and push them to a registry that works and is pullable by your cluster's docker daemons.  Then, you can edit the CRD for Black Duck installations to reflect the correct repositories and tags.  An example for gcr.io is below, which you can adopt to your own registry as needed. Note that if your registry is on a custom port, it goes in the "DockerRepo" field of the CRD YAML, below.

1) Pushing Black Duck images into your repository

For each image being pulled (consult with Black Duck support for a list or grep them out of your replication controllers), you will have to push the image to your registry, for example:

```
docker pull docker.io/blackducksoftware/blackduck-webapp:5.0.0
docker tag  myinternalreg:5000/blackducksoftware/blackduck-webapp:5.0.0 docker.io/blackducksoftware/blackduck-webapp:5.0.0
docker push myinternalreg:5000/blackducksoftware/blackduck-webapp:5.0.0
```
2) When you are done, you will need to update the CRD descriptions in a manner similar to the following:

```
 dockerRegistry: gcr.io # Required
 dockerRepo: gke-verification/blackducksoftware
 hubVersion: 5.0.0 # Required
```


