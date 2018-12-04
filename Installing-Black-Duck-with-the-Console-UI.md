## Introduction

This page describes how to deploy an instance of the Black Duck server using the Synopsys Operator Console UI.

## Launching the Synopsys Operator Console UI

The Synopsys Operator Console UI is a web-based UI that is integrated into the Synopsys Operator. To launch the Console UI in the browser of your choice, see the appropriate section in the [[Usage Guide]] page.

## Installing Black Duck

Once you have the Console UI up and running, press the "Black Duck Instances" link, then press the "Create" button. There are many configurable fields. Each is described, below.

#### Namespace
The name of the namespace you want to install Black Duck in. Generally, you want each Black Duck instance to be in its own namespace.

#### Size
This is the size of the Black Duck instance.  Options are "Small", "Medium", "Large", and "X-Large". The option you pick affects:
* Number of CPU cores
* Amount of Memory
* The number of replicas of certain Black Duck containers (JobRunner, Black Duck Scan, etc.)

A "Small" deployment requests ??? CPU Cores and ??? Memory. An "X-Large" deployment requests ??? CPU Cores and ??? Memory. Pick the size that matches your cluster's resources.

#### Backup Support
This field specifies whether your Black Duck database will be periodically backed up. Each new backup overwrites its predecessor.

If you are installing for a demo, proof-of-concept, or other non-production use, it easiest to select "No".  For production use, it is recommended to select "Yes".

The following two fields are enabled only if you select "Yes":

  #### Backup Interval
  An integer value specifying how often the database is backed up, expressed in the units specified in next field.

  #### Backup Unit
  The unit of the Backup Interval.

If you select "Yes", then note that you must specify the PVC Storage Class, Scan Type, and PVC Claim Size, described below.

#### Clone DB
This drop-down provides a list of Black Duck instances that have periodic backups enabled. The databases from these instances can be cloned to pre-populate the new Black Duck server you are creating.

Note: If you choose to clone a DB, then in the "NFS Server" field make sure you specify the IP address of the NFS Server that stores the backup you specified so that the DB can be accessed. Cloning is supported from NFS servers only.

#### Persistent volumes
The following fields relate to persistent volume claims. This is used by both the backup and clone mechanisms to store Black Duck databases.

  #### PVC Storage Class
  This is a list of storage classes configured in your cluster.

  #### Scan Type
  This field exists solely to help populate the PVC Claim Size (described below).
  * If you are using OpsSight to scan containers, then select "Images".  This will request a large database.
  * If you are scanning source code, then select "Artifacts".  This will request a smaller database.
  * Select "Custom" if you intend to fill out the size manually, below.

  #### PVC Claim Size
  This field tells the cluster how much storage to request from the underlying persistent storage class.

  #### NFS Server
  This is the IP address of the NFS server.

#### Certificate Name
Each Black Duck instances responds to HTTPS requests, and therefore, needs a certificate for authentication. If you choose "default", then Synopsys Operator will create a self-signed certificate that will be made available to the Black Duck server via a Kubernetes secret.

If you would like to provide your own custom certificate, select "manual", and the two following mandatory fields will appear:

  #### Certificate
  In this field, place all the X.509 certificate information for your custom cert.

  #### Certificate Key
  Specify the private key of the certificate.

#### Container Image Tags

The Container Image Tags section lists the images that will be requested to create the Black Duck instance.

The container image tags are editable. There are two main reasons you might wish to edit the tags:
1. To change the version of the Black Duck instance to install
2. To change the registry from which Black Duck images are pulled

_Changing Image Versions_

If you wish to install a version of Black Duck different from the default, please contact Black Duck support to get the proper version value for each container.

_Changing Image Registry_

By default, Synopsys Operator will pull images from Docker Hub.  If you wish to pull images from a secure registry you must first put the Black Duck images in that registry.  For instructions, see [[Pushing Operator Images to a Secure Registry]].

Once the Black Duck images are in the secure registry, you can edit the Container Image Tags to point to that registry.  The format is:
```
<registry>/<project>/<image-name>:<version>
```
For example, you might change:
```
blackducksoftware/blackduck-cfssl:1.0.0
```
to
```
registry.connect.redhat.com/blackducksoftware/blackduck-cfssl:1.0.0
```

#### Environment Variables

The Environment Variables section lists several parameters that are used when installing the Black Duck instance. 
 Most of the items here will not need to be changed.  

_Adding Environment Variables_

The Console UI gives the ability to add new environment variables.  To add an environment variable, place the cursor at the end of any environment variable and press Enter. 

_Common Environment Variable Configurations_

This section describes the few variables you may wish to add or change:

* Changing the Black Duck Version

The HUB_VERSION variable specifies the version of Black Duck you are installing. It is used by the Black Duck instances to know what version it is and which version of the scan client to use.  If you haven't changed the versions in the Container Image Tags, then you won't need to change HUB_VERSION - you can just take the default. 

* Disabling IPv6

Black Duck requires IPv6 to be enabled in order to function properly. If you want to install a Black Duck instance in a cluster that has IPv6 disabled, then two environment variables must be set:

First, edit "IPV4_ONLY" and set the value to "1".  Next, add a "BLACKDUCK_HUB_SERVER_ADDRESS" variable and set the value to "0.0.0.0".

* Enabling a Proxy

If you need to configure Black Duck to work with external proxies (i.e., you need to access Black Duck's registration or Knowledge Base services on the external Internet), then work with the proxy server administrator to get the following required information:

  * HUB_PROXY_SCHEME:https
  * HUB_PROXY_HOST:proxy.my.company
  * HUB_PROXY_PORT:8080

Once this is done, create these three environment variables with the appropriate values.