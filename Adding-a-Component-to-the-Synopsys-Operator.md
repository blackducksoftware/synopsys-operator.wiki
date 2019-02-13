## Overview
A Custom Resource Definition (CRD) extends the Kubernetes API by allowing you to create your own resources that it will recognize.

A Controller allows you to define custom functionality for a CRD. For example, a Controller can create a deployment when a Custom Resource is created in the cluster.

The Synopsys-Operator allows you to manage the Controllers for various CRDs. 

This guide will walk you through creating your own Controller and CRD for the Synopsys-Operator. 

## Quick Guide

Run the generate-crd.sh script

    ./generate-crd.sh <crd_name> <crd_version>

Modify cmd/operator/run.go to add your CRD's controller to the Synopsys-Operator. Add the following code snippet:   

    ...
    <crd_name>Controller := sample.NewCRDInstaller(deployer.Config, deployer.KubeConfig, deployer.KubeClientSet, bdutil.Get<Crd_name>DefaultValue(), stopCh)
    deployer.AddController(<crd_name>Controller)
    ...

Create new files and/or modify <crd_name>deployment.go to create your own horizon components. 

Modify GetComponents() in <crd_name>.go to add your horizon components to the ComponentList. 

Create a new image for the Synopsys-Operator (pushing to Github will generate one).

Modify the "Image" field in /install/common/default-values.json to point to the new image.

Add removing your CRD to the Synopsys-Operator cleanup scripts. Add 'oc delete crd samples.synopsys.com' to install/openshift/cleanup.sh and 'kubectl delete crd samples.synopsys.com' to install/kube/cleanup.sh.

## Complete Guide

### Create a CRD and CRD Client

**Step 1 - Create a CRD Directory in the Synopsys-Operator Repository**

Create the directory /pkg/api/<crd_name>

Create the directory /pkg/api/<crd_name>/v1/

**Step 2 - Create Configuration Files for the CRD**

Copy these files into your CRD Directory

* /pkg/api/sample/v1/doc.go
* /pkg/api/sample/v1/register.go
* /pkg/api/sample/v1/types.go
* /pkg/api/sample/register.go

Edit each of these files by replacing "sample" with your lowercase CRD name and "Sample" with your Capitalized CRD name.

**Step 3 - Generate the CRD and CRD Client**

Update the /hack/update-crds.sh to include the name and version of your CRD.  
e.g.: We added "sample" and "v1":

    crds=( hub opssight alert sample <crd_name> )
    crdVersions=( v2 v1 v1 v1 <crd_version> )

Run the command:  
    $ ./update-crds.sh

You should see the following output:  

    ...  
    Generating deepcopy funcs  
    Generating clientset for <crd_name>:v1 at github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>/client/clientset  
    Generating listers for <crd_name>:v1 at github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>/client/listers  
    Generating informers for <crd_name>:v1 at github.com/blackducksoftware/synopsys-operator/pkg/<crd_name>/client/informers  

This update-crds.sh script will create:

* /pkg/api/<crd_name>/v1/zz_generate.deepcopy.go
* /pkg/<crd_name> 
* The /pkg/<crd_name>/client

The script uses the k8s.io code-generator to create a client set for your CRD in the /pkg/<crd_name>/client directory. The client set allows us to interact with the CRD.

Congratulations! You now have your own Custom Resource Definition.

### Create a Controller for your CRD

**Step 1 - Create a CRD Installer**

Copy the file pkg/sample/crdinstaller.go into pkg/<crd_name>/crdinstaller.go

Edit the file by changing "sample" to lowercase <crd_name> and "Sample" to capitalized <crd_name>.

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

This is what the Synopsys-Operator uses to manage the Controller and the CRD.

**Step 2 - Create a CRD Controller**

Copy the file crdcontroller.go from /pkg/sample/crdcontroller.go into /<crd_name>/crdcontroller.go

Edit the file to import <crd_name> instead of "sample".

This file has a Kubernetes Controller with following functions. It will use our Handler to manage events for your CRD.   
Functions: 
* Run() - creates informers to notify our controller of CRD events
* HasSynced() - Checks if informers have synced
* runWorker() - loop to process new events (items)
* processNextItem() - processes an event by calling the Handler

**Step 3 - Create a CRD Handler**

Copy the file pkg/sample/crdhandler.go into pkg/<crd_name>/crdhandler.go

Edit the file by changing "sample" to lowercase <crd_name> and "Sample" to capitalized <crd_name>.

This file will container a HandlerInterface.  

    type HandlerInterface interface {
        ObjectCreated(obj interface{})
        ObjectDeleted(obj string)
        ObjectUpdated(objOld, objNew interface{})
    }

The HandlerInterface defines what to do when your CRD is Created, Deleted, or Updated such as creating/deleting kubernetes resources and changing the state of those resources.

We will use the Handler's functions to create/delete resources using a Creater type (see next step). 

**Step 4 - Create a Creater**

Copy /pkg/sample/samplecreater.go into /pkg/<crd_name>/<crd_name>creater.go

Change "sample" to lowercase <crd_name> and "Sample" to capitalized <crd_name>.

This file will contain the following functions.

    func New<crd_name>Creater()
    func Create<crd_name>()
    func Delete<crd_name>()

Create<crd_name>() deploys resources into the cluster.  
Delete<crd_name>() deletes resources from the cluster. 

**Step 5 - Create a Type for your CRD**

Copy /pkg/sample/sample.go into /pkg/<crd_name>/<crd_name>.go

Change sample to lowercase <crd_name> and Sample to capitalized <crd_name>.

This file defines a type (<crd_name>SpecConfig) that represents the Kubernetes Resources of your CRD.

The components for your CRD will be added to the components list in the GetComponents() function.

**Step 6 - Create components for your CRD's kubernetes resources**

Update the Spec with data that you would like to use when creating your resource:  
Update the <crd_name>Spec for your resource at /api/<crd_name>/v1/types.go.

Run /hack/update_crds.sh again to update your CRD client with the changes.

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

**Step 2 - Create a New Build of the Synopsys-Operator**

Push your changes to Github. This will cause a new master image of the Synopsys-Operator to be created with your CRD and Controller. 

Modify the "Image" field in /install/common/default-values.json to point to the new image.

**Step 3 - Deploy the Synopsys-Operator into your cluster**

Run the script /install/(kube/openshift)/install.sh

Wait for the pods to be 'Running'. Then, try the command $ kubectl get <crd_name> . You should see that the cluster appears to recognize the name of your resource. Since you have not created any yet, there should be no resources found. 

**Step 4 - Create a Yaml/Json for Your CRD**

Copy /examples/sample.json

Fill out the kubernetes parameters: apiVersion, kind, metadata.

The spec field is based on your CRD's spec that you created earlier. Go to pkg/api/<crd_name>/v1/types.go. Model the format of the struct <Crd_name>Spec. 

**Step 5 - Create Your CRD with the Synopsys-Operator**

Execute $oc/kubectl create -f <crd_name>.json

After executing $oc/kubectl get <crd_name>  you should see your CRD in the list of resources.

**Step 6 - Let the Synopsys-Operator Clean Up**

Make sure you allow the Synopsys-Operator to clean up after itself. 

Add removing your CRD to the Synopsys-Operator cleanup scripts:  
* Add 'oc delete crd samples.synopsys.com' to install/openshift/cleanup.sh
* Add 'kubectl delete crd samples.synopsys.com' to install/kube/cleanup.sh  
 