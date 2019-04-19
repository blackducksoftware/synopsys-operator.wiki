# Overview

**`synopsysctl`** is a command line tool that leverages the `synopsys-operator` to manage Synopsys Resources in Kubernetes and/or Openshift.

Most users will work with the `synopsys-operator` using the **`synopsysctl`** CLI tool. That tool is downloaded from the [GitHub Releases](https://github.com/blackducksoftware/synopsys-operator/releases) page for the `synopsys-operator`.

The **`synopsysctl`** client is provided in Mac, Windows, and Linux binary formats, download the appropriate client to your local laptop or workstation to work with a remote Operator.

**Main Functionality**
* Deploy and destroy the `synosys-operator` in your cluster
* Update the `synosys-operator`
* Create and delete Synopsys Resources
* Update Synopsys Resources
* Get information about Synopsys Resources

**Contents**
* [Basic Syntax](https://github.com/blackducksoftware/synopsys-operator/wiki/Synopsysctl#basic-syntax)
* [Downloading the **`synopsysctl`** binary](https://github.com/blackducksoftware/synopsys-operator/wiki/Synopsysctl#downloading-the-synopsysctl-binary)
* [Quick Start](https://github.com/blackducksoftware/synopsys-operator/wiki/Synopsysctl#quick-start)
* [Examples: Common Operations](https://github.com/blackducksoftware/synopsys-operator/wiki/Synopsysctl#examples-common-operations)
* [Troubleshooting](https://github.com/blackducksoftware/synopsys-operator/wiki/Synopsysctl#troubleshooting)

***

# Basic Syntax

Use the following syntax to run **`synopsysctl`** commands from your terminal window:

    $ ./synopsysctl [COMMAND] [RESOURCE] [sub_command] [NAMESPACE] [flags]

* `COMMAND` : The main command you want **`synopsysctl`** to execute
* `RESOURCE` : The type of Synopsys Resource to apply the command to
* `sub_command` : Additional commands specific to a Synopsys Resource
* `NAMESPACE` : The Namespace of the Synopsys Resource
* `flags` : Optional flags to configure a command

***

# Downloading the Synopsysctl Binary

Get the latest release from this repo's [GitHub Releases](https://github.com/blackducksoftware/synopsys-operator/releases)

***

# Quick Start

### 1. Download the Synopsysctl Binary

Refer to the documentation [above](https://github.com/blackducksoftware/synopsys-operator/wiki/Synopsysctl#downloading-the-synopsysctl-binary). 

### 2. Log Into Your Cluster

Make sure your kubeconfig is pointing to your cluster by logging in. 

`$ minikube start` will automatically do this for you.

### 3. Deploy the Synopsys-Operator

#### Exposing UI:
`$ ./synopsysctl deploy -e=LOADBALANCER`

#### Without exposing UI
`$ ./synopsysctl deploy`

#### Other options
`$ ./synopsysctl deploy --help` will show all the flags you can deploy with.


### 4. Create a Resource

`$ ./synopsysctl create blackduck myBlackDuck`

***

# Examples: Common Operations 

## Useful Commands for the Synospys-Operator

```
# Deploying the Synopsys-Operator
$ ./synopsysctl deploy

# Removing the Synopsys-Operator
$ ./synopsysctl destroy

# Updating the Synopsys-Operator
$ ./synopsysctl update operator -i=NEW_IMAGE
```

## Useful Commands for BlackDuck

```
# Creating a BlackDuck
$ ./synopsysctl create blackduck myBlackDuck

# Dry Run Creation of BlackDuck - Prints Config to Terminal (Doesn't Deploy)
$ ./synopsysctl create blackduck myBlackDuck --mock

# Configuring BlackDuck When Deploying
$ ./synopsysctl create blackduck myBlackDuck --version="2019.2.2"

# Removing a BlackDuck
$ ./synopsysctl delete blackduck myBlackDuck

# Listing BlackDucks in Your Cluster
$ ./syopsysctl get blackducks

# Updating a BlackDuck
$ ./synopsysctl update blackduck myBlackDuck --size="large"

# Editing a BlackDuck (Caution: Similar to root privileges, can harm your resource)
$ ./synopsysctl edit blackduck myBlackDuck --external-postgres-admin="admin"

# Get Information About a BlackDuck
$ ./synopsysctl describe blackduck myBlackDuck
```

## Useful Commands for OpsSight

```
# Creating an OpsSight
$ ./synopsysctl create opssight myOpsSight

# Dry Run Creation of OpsSight - Prints Config to Terminal (Doesn't Deploy)
$ ./synopsysctl create opssight myOpsSight --mock

# Configuring OpsSight When Deploying
$ ./synopsysctl create opssight myOpsSight --blackduck-max-count=1

# Removing an OpsSight
$ ./synopsysctl delete opssight myOpsSight

# Listing OpsSights in Your Cluster
$ ./syopsysctl get opssights

# Updating an OpsSight
$ ./synopsysctl update opssight myOpsSight --defaultcpu="5M"

# Editing an OpsSight (Caution: Similar to root privileges, can harm your resource)
$ ./synopsysctl edit opssight myOpsSight --perceptor-name="myPerceptor"

# Get Information About an OpsSight
$ ./synopsysctl describe opssight myOpsSight
```

## Useful Commands for Alert

```
# Creating an Alert
$ ./synopsysctl create alert myAlert

# Dry Run Creation of Alert - Prints Config to Terminal (Doesn't Deploy)
$ ./synopsysctl create alert myAlert --mock

# Configuring Alert When Deploying
$ ./synopsysctl create alert myAlert --port=8443

# Removing an Alert
$ ./synopsysctl delete alert myAlert

# Listing Alerts in Your Cluster
$ ./syopsysctl get alerts

# Updating an Alert
$ ./synopsysctl update alert myAlert --persistent-storage=true

# Editing an Alert (Caution: Similar to root privileges, can harm your resource)
$ ./synopsysctl edit alert myAlert --expose-service="OPENSHIFT"

# Get Information About an Alert
$ ./synopsysctl describe alert myAlert
```

***

# Troubleshooting

## Wrong Kubectl Version

Error Message: fork/exec /usr/local/bin/kubectl: exec format error

Synopsysctl uses `kubectl` or `oc` for some functionality. If the wrong version of `kubectl` or `oc` is being used then this can lead to issues executing commands. A common situation that this occurs is when using kipp's `kubectl`.



