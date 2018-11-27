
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