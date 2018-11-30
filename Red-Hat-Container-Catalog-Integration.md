By default, the Synopsys Operator and OpsSight Connector installation mechanisms will attempt to pull installation images from docker.io ([Docker Hub](https://hub.docker.com/)). 

These Synopsys images are also stored in the [Red Hat Container Catalog](https://access.redhat.com/containers/), and you can optionally instruct the installation mechanisms to pull from there instead.

Reasons for pulling images from the Red Hat Container Catalog would include:
* The Red Hat Container Catalog images are independently vetted by Red Hat as being a secure and trusted component of the Red Hat Enterprise Linux ecosystem
* These images are based on *RHEL* and scratch, rather than *centos* and scratch.

If you'd like to pull Synopsys images from the Red Hat Container Catalog rather than from Docker Hub, follow the special instructions for installing from "secure registries".  In those instructions, you will be asked for the "image path".  For the Red Hat Container Catalog, the image path is "registry.connect.redhat.com".
