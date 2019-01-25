# WORK IN PROGRESS (To Do...)

# Overview
A Custom Resource Definition (CRD) allows you to create resources that kubernetes can recognize.

A Controller allows you to define custom functionality for when a CRD is created. For example, a Hub controller will create various pods when it sees a Hub CRD.

The Synopsys-Operator allows you to manage the Controllers for various CRDs. 

This guide will walk you through creating your own Controller and CRD for the Synopsys-Operator. 

# Guide
**Step 1 - Create a CRD Directory in the Synopsys-Operator Repository**

Create a directory for your CRD at /pkg/api/<crd_name>
Create a directory for your CRD at /pkg/api/<crd_name>/v1/

**Step 2 - Create Configuration Files for the CRD**

Copy these files into your CRD Directory

* /pkg/api/template/v1/register.go
* /pkg/api/template/register.go
* /pkg/api/template/v1/doc.go
* /pkg/api/template/v1/types.go

Edit these files by replacing "template" and "Template" with the name of your new crd.

**Step 3 - Generate the CRD**

Update the /hack/update-crds.sh to include the name and version of your new resource.  
e.g.: We added "template" and "v1" to each array:

    crds=( hub opssight alert template )
    crdVersions=( v2 v1 v1 v1 )

Run ./update-crds.sh

This will create:

* /pkg/api/<your_component>/v1/zz_generate.deepcopy.go - file that copies functions
* /pkg/<your_component> - directory with boilerplate kubernetes code for developing a CRD 
* The /pkg/<your_component>/client - more boilerplate

**Step 4 - Create a Controller for the CRD**

Copy these files from /pkg/template/ into /pkg/<your_component>

* crdinstaller.go - defines the spec
* crdcontroller.go - keeps commands queued, manages logging, etc.
* crdhandler.go -  interfaces with kube

Edit these files by replacing "template" and "Template" with the name of your new crd.

Congratulations! You now have a basic template for a Synopsys-Operator CRD.

This template has boilerplate code that can be modified to provide the functionality you need. 

**Step 5 - Customizing the functionality of your Controller**

Copy these files into /pkg/<your_component>

* /pkg/template/deployer.go - 
* /pkg/template/creater.go

Edit these files by replacing "template" and "Template" with the name of your new crd.

Edit /cmd/operator/run.go :

Add to imports: "github.com/blackducksoftware/synopsys-operator/pkg/<your component>"  
Add controller to protoform:

    templateController := template.NewCRDInstaller(deployer.Config, deployer.KubeConfig, deployer.KubeClientSet, bdutil.GetTemplateDefaultValue(), stopCh)
    deployer.AddController(templateController)


