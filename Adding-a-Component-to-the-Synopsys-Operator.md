## Overview
A Custom Resource Definition (CRD) allows you to create resources that kubernetes can recognize.

A Controller allows you to define custom functionality for when a CRD is created. For example, a Hub controller will create various pods when it sees a Hub CRD.

The Synopsys-Operator allows you to manage the Controllers for various CRDs. 

This guide will walk you through creating your own Controller and CRD for the Synopsys-Operator. 

## Guide

### Create a CRD and CRD Client

**Step 1 - Create CRD Directories in the Synopsys-Operator Repository**

Create the directory /pkg/api/<crd_name>

Create the directory /pkg/api/<crd_name>/v1/

**Step 2 - Create Configuration Files for the CRD**

Copy these files into your CRD Directory

* /pkg/api/sample/v1/doc.go
* /pkg/api/sample/v1/register.go
* /pkg/api/sample/v1/types.go
* /pkg/api/sample/register.go

Edit these files by replacing "sample" with the lowercase CRD name. 

Edit these files by replacing "Sample" with the Capitalized CRD name.

**Step 3 - Generate the CRD and CRD Client**

Update the /hack/update-crds.sh to include the name and version of your new resource.  
e.g.: We added "template" and "v1" to each array:

    crds=( hub opssight alert sample <crd_name> )
    crdVersions=( v2 v1 v1 v1 v1 )

Run the command $ ./update-crds.sh

    ...
    Generating deepcopy funcs
    Generating clientset for <crd_name>:v1 at github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>/client/clientset
    Generating listers for <crd_name>:v1 at github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>/client/listers
    Generating informers for <crd_name>:v1 at github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>/client/informers

This script will create:

* /pkg/api/<your_component>/v1/zz_generate.deepcopy.go - file that copies functions
* /pkg/<your_component> - directory with boilerplate kubernetes code for developing a CRD 
* The /pkg/<your_component>/client - more boilerplate

The script uses the k8s.io code-generator to create a client set for your CRD in the /pkg/<crd_name>/client directory.

### Create a Controller for your CRD

**Step 1 - Create a CRD Installer for your CRD**

Copy the file pkg/sample/crdinstaller.go into pkg/<crd_name>/crdinstaller.go

Change sample to lowercase <crd_name> and Sample to capitalized <crd_name>.

This file will contain a ProtoformControllerInterface.  
/pkg/crds/controllers.go

    type ProtoformControllerInterface interface {
        CreateClientSet() error
        Deploy() error // Adds CRD to the Cluster
        PostDeploy()
        CreateInformer() // Notifies your controller of an event to your CRD
        CreateQueue()
        AddInformerEventHandler()
        CreateHandler() // Creates, Updates, and Deletes your CRD
        CreateController()
        Run()
        PostRun()
    }

**Step 2 - Create a CRD Controller for your CRD**

Copy the file crdcontroller.go from /pkg/sample/crdcontroller.go into /<crd_name>/crdcontroller.go

Edit the file to import <crd_name> instead of 'sample'.

This file has a Kubernetes Controller with functions Run(), HasSynced(), runWorker(), and processNextItem().

**Step 3 - Create a CRD Handler for your CRD**

Copy the file pkg/sample/crdhandler.go into pkg/<crd_name>/crdhandler.go

Change sample to lowercase <crd_name> and Sample to capitalized <crd_name>.

This file will container a HandlerInterface.  

    type HandlerInterface interface {
        ObjectCreated(obj interface{})
        ObjectDeleted(obj string)
        ObjectUpdated(objOld, objNew interface{})
    }

**Step 4 - Create a Creater for your CRD**

Copy /pkg/sample/samplecreater.go into /pkg/<crd_name>/<crd_name>creater.go

Change sample to lowercase <crd_name> and Sample to capitalized <crd_name>.

The Handler calls functions in this file to Create and Delete your CRD Resources.  
This file will contain the following functions.

    func New<crd_name>Creater()
    func Create<crd_name>()
    func Delete<crd_name>()

Modify these functions to create your resources. We recommend using the Horizon API outlined in the next few steps.

**Step 5 - Create a Creater for your CRD Resource**

Copy /pkg/sample/sample.go into /pkg/<crd_name>/<crd_name>.go

Change sample to lowercase <crd_name> and Sample to capitalized <crd_name>.

The components for your CRD will be added to the components list in the GetComponents() function.

**Step 6 - Create components for your CRD's kubernetes resources **

Update the Spec with data you would like to use when creating your resource:  
Update the <crd_name>Spec for your resource at /api/<crd_name>/v1/types.go. This Spec can be populated with Yaml files and the values can be used to create your resources.

Run /hack/update_crds.sh again.

Create a file for each Kubernetes Resource.  
Example: <crd_name>deployment.go for a deployment for your CRD. Look at pkg/sample/sampledeployment.go.

Add your components to GetComponents() in /pkg/<crd_name>/<crd_name>.go .

### Add your Controller to the Synopsys-Operator

**Step 1 - Add your controller to Protoform**

Edit /cmd/operator/run.go :

Add to imports: "github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>"  

Add your Controller to protoform:

    deployer, err := protoform.NewController(configPath)
    ...
    sampleController := sample.NewCRDInstaller(deployer.Config, deployer.KubeConfig, deployer.KubeClientSet, bdutil.GetTemplateDefaultValue(), stopCh)
    deployer.AddController(templateController)
    ...
    err = deployer.Deploy()

The function Deploy(), from the protoform 'deployer', will call the Deploy() function of each Controller. The Controller's Deploy() function uses Horizon to add your Custom Resource Definition into the cluster.

**Step 2 - Test with Synopsys-Operator**

Push your changes to Github. This will cause a new master image of the Synopsys-Operator to be created with your CRD and Controller. 

Create a Synopsys-Operator in your cluster with the new image.

Wait for the pods to be 'Running'. Then, try the command $ kubectl get <crd_name> . You should see that the cluster appears to recognize the name of your resource. Since you have not created any yet, there should be no resources found. 