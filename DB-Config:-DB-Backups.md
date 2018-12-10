## Introduction

This document describes using emptyDir with Postgres, but backing up data regularly to a persistent volume. 

It is the recommended approach for environments like OpsSight, for the following reasons:
* Black Duck's Postgres database can be fragile if run on unpredictable filesystems, such as GlusterFS or even a slow NFS device. 
* The OpsSight Connector has a high rate of scanning, so high-performance is a priority
* The backup option protects against data loss
* It can be configured using Synopsys Operator

## Using Synopsys Operator

The easiest way to deploy Black Duck configured with database backups is to use the Synopsys Operator. See [[Black Duck Installation Parameters]] for details.

## Manual Configuration

Note: The following is provided only for Black Duck instances **not** deployed with Synopsys Operator.  See [[Installing Black Duck in Clusters not Running the Operator]] for details.

For database backups, you can either use NFS or Storage Classes, both of which are described below. Pick whether you want to use an NFS path (this allows you to clone arbitrary Black Duck instances from the same backups) or use PVCs.

To configure periodic DB backups, set the following parameters in your Black Duck CRD on creation. This consists of editing 2 sets of parameters, which we'll walk through step by step.

#### Part 1: Enable Black Duck storage support

```
  backupSupport: "Yes" 
  backupInterval: "1" # any integer value is fine here.
  backupUnit: "Days" # You can replace this with (Days, Weeks, or Months).
```

#### Part 2: Choose whether you want to use NFS or Dynamic provisioning

There are two ways to provision Black Duck instances: give us a NFS IP and we'll handle making the volumes ~ or give us a storage class, and we'll handle making a new volume for every Black Duck instance.

_Example 1_: Specify a single NFS path for persistent backups to a single file share.

```
  nfsServer: my.nfs.path # IP or hostname of an NFS server
  pvcClaimSize: 10Gi # this is used to create a PVC and PV to the NFS mount.
  pvcStorageClass: none # this is required so that we don't use dynamic provisioning
```

_Example 2_: Specify a storage class for dynamically created persistent backups.

```
  pvcClaimSize: 10Gi 
  pvcStorageClass: my-slow-class # since there is no NFS server, we need a storage class name.
```

### Final Configuration

An example CRD for a Black Duck instance that uses an NFS server to do periodic backups is provided below.

```
apiVersion: synopsys.com/v1
kind: Hub
metadata:
  clusterName: ""
  name: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hyphens.
spec:
  namespace: hub-test # Required, lowercase letters, numbers, and hyphens only. Cannot start or end with hyphens.
  backupSupport: "Yes" # Required, possible values are 'Yes', 'No'
  backupInterval: "1" # Required only if the Backup support is 'Yes'. It should be integer value
  backupUnit: Minute(s) # Required only if the Backup support is 'Yes'. Possible values are 'Minute(s)', 'Hour(s)', 'Day(s)', 'Week(s)'
  certificateName: default # Required, possible values are 'default', 'manual' or other hub names
  certificate: "" # Required if certificate name is manual
  certificateKey: "" # Required if certificate name is manual
  dbPrototype: "empty" # Required, possible values are empty or other Black Duck names
  dockerRegistry: docker.io # Required
  dockerRepo: blackducksoftware # Required
  hubVersion: 5.0.0 # Required
  flavor: small # Required, possible values are 'small', 'medium', 'large' or 'opssight'
  nfsServer: <<NFS Server>> # Required only if either 'Clone' hub is enabled or 'Backup Support' is enabled with auto provision disabled in storage classes
  pvcClaimSize: 10Gi # Required if the Backup is enabled
  pvcStorageClass: none # Required only if either 'Clone' hub is enabled or 'Backup Support' is enabled. possible values are 'none' if you want to disable auto provision or the name of the storage class in the cluster
  scanType: Custom # Required, if the Backup is enabled. possible values are Artifacts, Images or Custom
  hubType: worker # Required, possible values are 'master' or 'worker'
```
