This page contains a number of commands that you mind find useful when working with Synopsys Operator.

**To print images for a Black Duck deployment:**

`kubectl get pods -n <namespace> -o yaml | grep image | grep -v Pull`

**To show if any containers are pending:**

`kubectl describe <pod> -n <namespace>`

**To show why a container won't schedule:**

`kubectl get pods -o yaml -n <namespace>` 

**To delete a Black Duck instance:**

`kubectl delete hub <namespace> ; kubectl delete ns <namespace>`

Note: Don't worry if the web UI takes a while to update. It may take several minutes.




