
 - create a Hub

```
kubectl create -f ../../examples/hub.yaml
```

 - create an OpsSight instance

```
kubectl create -f ../../examples/opssight.yaml
```

 - create an alert instance

```
kubectl create -f ../../examples/alert.yaml
```

 ### OpenShift

 - find the deploy script

```
cd install/openshift
```

 - run the script

```
./install.sh my-favorite-namespace <your_favorite_hub_registration_key> master
```

 - create a Hub

```
oc create -f ../../examples/hub.yaml
```

 - create an OpsSight instance

```
oc create -f ../../examples/opssight.yaml
```

 - create an alert instance

```
oc create -f ../../examples/alert.yaml
```

# Other stuff

Need to document:

* blackduckctl
* how if install multiple hubs, opssight will round-robin to them.
* Synopsys Operator Console UI