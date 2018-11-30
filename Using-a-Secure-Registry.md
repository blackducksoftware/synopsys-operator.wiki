## Introduction

This page describes how to grab the Synopsys Operator image and push it into a secure registry.

First, clone the synopsys-operator repo:
```
git clone https://github.com/blackducksoftware/synopsys-operator
```

Now, run these commands:
```
cd download/operator
./operator-images.sh
```

Now, the images will be in this directory:
```
download/operator/opssight-images
```

In order to push the Operator images to private registry, need to run:
```
cd download/operator
./operator-images.sh --push -p <<DOCKER_PROJECT>> -u <<DOCKER_USER>>
```