## Overview

This guide will walk you through creating your own Controller and Custom Resource Definition (CRD) for the Synopsys-Operator. 

A CRD extends the Kubernetes API by allowing you to create your own resources. The CRD can contain custom metadata.

A Controller allows you to define custom functionality for a CRD. The Controller can use the metadata in the CRD to create the functionality.

## Quick Guide

**Step 1 - Run the generate-crd.sh script**

Run the Command:  
`./hack/generate-crd.sh <crd_name> <crd_version>`

**Step 2 - Add Your Controller to the Synopsys-Operator**

Open cmd/operator/run.go and add the following code snippet:   

    ...
    <crd_name>Controller := sample.NewCRDInstaller(deployer.Config, deployer.KubeConfig, deployer.KubeClientSet, bdutil.Get<Crd_name>DefaultValue(), stopCh)
    deployer.AddController(<crd_name>Controller)
    ...

**Step 3 - Create Kubernetes Resources for Your CRD**

Create new files and/or modify <crd_name>deployment.go to create your own horizon components. 

Modify GetComponents() in <crd_name>.go to add your horizon components to the ComponentList. 

**Step 4 - Deploy the Synopsys-Operator to Your Cluster**

Create a new image for the Synopsys-Operator (pushing to Github will generate one).

Modify the "Image" field in /install/common/default-values.json to point to the new image.

Add removing your CRD to the Synopsys-Operator cleanup scripts   
* Add 'oc delete crd samples.synopsys.com' to install/openshift/cleanup.sh 
* Add 'kubectl delete crd samples.synopsys.com' to install/kube/cleanup.sh

Run the command:  
`$ install/(kube/openshift)/install.sh`

## Complete Guide

### Step 1 - Create a CRD and CRD Client

**Step 1.1 - Create a Directory for the CRD in the Synopsys-Operator Repository**

Create the directory /pkg/api/<crd_name>

Create the directory /pkg/api/<crd_name>/v1/

**Step 1.2 - Create Configuration Files for the CRD**

Copy these files into your CRD Directory

* /pkg/api/sample/v1/doc.go
* /pkg/api/sample/v1/register.go
* /pkg/api/sample/v1/types.go
* /pkg/api/sample/register.go

Edit each of these files by replacing "sample" with your lowercase <crd_name> and "Sample" with your Capitalized <Crd_name>.

**Step 1.3 - Generate the CRD and CRD Client**

Update the /hack/update-crds.sh to include the name and version of your CRD.  
e.g.: We added "sample" and "v1":

    crds=( hub opssight alert sample <crd_name> )
    crdVersions=( v2 v1 v1 v1 <crd_version> )

The script uses the k8s.io code-generator to create a client set for your CRD. The client set allows us to write code that interacts with the CRD.

Run the command:  
`$ ./hack/update-crds.sh`

The update-crds.sh script will create:

* /pkg/api/<crd_name>/v1/zz_generate.deepcopy.go
* /pkg/<crd_name> 
* The /pkg/<crd_name>/client

Congratulations! You now have your own Custom Resource Definition and a Client Set for it.

### Step 2 - Create a Controller for your CRD

**Step 2.1 - Create a CRD Installer**

Copy the file pkg/sample/crdinstaller.go into pkg/<crd_name>/crdinstaller.go

Edit the file by replacing "sample" with your lowercase <crd_name> and "Sample" with your Capitalized <Crd_name>.

This file contains a ProtoformControllerInterface.  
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

This is what the Synopsys-Operator uses to manage it's Controller.

**Step 2.2 - Create a CRD Controller**

Copy the file /pkg/sample/crdcontroller.go into /<crd_name>/crdcontroller.go

Edit the file to import <crd_name> instead of "sample".

This file has a Kubernetes Controller with following functions. The Controller will use our Handler (see next step) to manage events for your CRD.   
Functions: 
* Run() - creates Informers to notify our Controller of CRD events
* HasSynced() - Checks if Informers have synced
* runWorker() - loop to process new events (items)
* processNextItem() - processes an event by calling the Handler

**Step 2.3 - Create a CRD Handler**

Copy the file pkg/sample/crdhandler.go into pkg/<crd_name>/crdhandler.go

Edit the file by replacing "sample" with your lowercase <crd_name> and "Sample" with your Capitalized <Crd_name>.

This file will container a HandlerInterface.  

    type HandlerInterface interface {
        ObjectCreated(obj interface{})
        ObjectDeleted(obj string)
        ObjectUpdated(objOld, objNew interface{})
    }

The Handler is used when an Informer notifies your Controller that an event has happened involving your CRD. This Handler defines what to do when your CRD is Created, Deleted, or Updated (think CRUD).

For these functions in crdhandler.go we use a Creater type (see next step) to execute our custom functionality for the CRD. 

**Step 2.4 - Create a Creater**

Copy /pkg/sample/samplecreater.go into /pkg/<crd_name>/<crd_name>creater.go

Edit the file by replacing "sample" with your lowercase <crd_name> and "Sample" with your Capitalized <Crd_name>.

This file will contain the following functions:   
* func New<crd_name>Creater()
* func Create<crd_name>() - deploys resources into the cluster
* func Delete<crd_name>() - deletes resources from the cluster

**Step 2.5 - Create a Type for your CRD**

Copy /pkg/sample/sample.go into /pkg/<crd_name>/<crd_name>.go

Edit the file by replacing "sample" with your lowercase <crd_name> and "Sample" with your Capitalized <Crd_name>.

This file defines a type (<crd_name>SpecConfig) that represents the Kubernetes Resources of your CRD.

The components for your CRD will be added to the components list in the GetComponents() function. The Creater (see previous step) will use this function to get the components for your CRD. 

**Step 2.6 - Create Components for your CRD's Kubernetes Resources**

Update the Spec with data that you would like to use when creating your resource:  
Open /api/<crd_name>/v1/types.go and add parameters to the <crd_name>Spec struct.

Update Your CRDs Client. Run the Command:  
`$ ./hack/update_crds.sh`

Create a file for each Kubernetes Resource.  
Example: <crd_name>deployment.go for a deployment.

Add each component to GetComponents() in /pkg/<crd_name>/<crd_name>.go .

### Step 3 - Add your Controller to the Synopsys-Operator

**Step 3.1 - Add your controller to Protoform**

Edit /cmd/operator/run.go :

Add to imports: "github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>"  

Add your Controller to runProtoform():

    deployer, err := protoform.NewController(configPath)
    ...
    sampleController := sample.NewCRDInstaller(deployer.Config, deployer.KubeConfig, deployer.KubeClientSet, bdutil.GetTemplateDefaultValue(), stopCh)
    deployer.AddController(templateController)
    ...
    err = deployer.Deploy()

Note:  
The function deployer.Deploy() at the bottom of runProtoform() is a protoform 'deployer'. It will call the Deploy() function of each Controller which uses Horizon to add your CRD (not its Kubernetes Resources) into the cluster.

**Step 3.2 - Create a New Build of the Synopsys-Operator**

Push your changes to Github. This will cause a new branch-image of the Synopsys-Operator to be created with your CRD and Controller. 

Modify the "Image" field in /install/common/default-values.json to point to the new image.

**Step 3.3 - Deploy the Synopsys-Operator into your cluster**

Run the Command:  
`$ ./install/(kube/openshift)/install.sh`

Try the command: `$ kubectl get <crd_name>`  
You should see that the cluster recognizes the name of your CRD. Since you have not created any yet, there should be no resources found. 

**Step 3.4 - Create a Yaml/Json for Your CRD**

Copy /examples/sample.json

Fill out the kubernetes parameters: apiVersion, kind, metadata.

The spec field is based on your CRD's spec that you created earlier. Go to pkg/api/<crd_name>/v1/types.go. Model the format of the struct <Crd_name>Spec. 

**Step 3.5 - Create Your CRD with the Synopsys-Operator**

Run the Command:  
`$ oc/kubectl create -f <crd_name>.json`

After executing '$ $oc/kubectl get <crd_name>`  you should see your CRD in the list of resources.

**Step 3.6 - Let the Synopsys-Operator Clean Up**

Make sure you allow the Synopsys-Operator to clean up after itself. 

Add the ability to remove your CRD to the Synopsys-Operator cleanup scripts:  
* Add 'oc delete crd samples.synopsys.com' to install/openshift/cleanup.sh
* Add 'kubectl delete crd samples.synopsys.com' to install/kube/cleanup.sh  
 