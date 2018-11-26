## Preconditions

 - have `kubectl` or `oc` set up and configured

## Steps

 - Clone this repo

```
git clone git@github.com:blackducksoftware/synopsys-operator.git
cd synopsys-operator
```

# Installing the Synopsys Operator

The Synopsys Operator is part o

```
git clone -b release-2.1.x --single-branch https://github.com/blackducksoftware/opssight-connector.git
cd opssight-connector/install/<kube or openshift>
./install.sh blackduck-operator <my-blackduck-reg-key> 2.1.0
```


### Kubernetes

 - find the deploy script

```
cd install/kube
```

 - run the script

```
./install.sh my-favorite-namespace <your_favorite_hub_registration_key> master
```
