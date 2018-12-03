## Introduction

Synopsys provides the **Synopsys Operator** to simplify the deployment of Black Duck software in Kubernetes and OpenShift clusters.  In addition to deploying software, the Synopsys Operator also monitors and maintains the state of the software it deploys.

If you would like to install Black Duck software without having the Synopsys Operator installed in your cluster (perhaps because you don't want the Operator monitoring and maintaining state), then there is a process you can follow.  The process is complex, but not impossible.  In short, you can install the Operator in a temporary local environment (for example, minikube or minishift), extract configuration information from it, then use this configuration information to bootstrap software installations in your cluster.

The steps below describe this procedure.

## Procedure

1) Pick a temporary sandbox Kubernetes environment.

The first step is installing a local copy of minishift or minikube.  On a Mac this can be as easy as `brew cask install minikube`, or you can run `minishift`.  These products run on any operating system: Windows, Mac, or Linux.  If you need a recommendation on how to set one up, contact Black Duck support,  or simply read kubernetes.io/docs/setup/minikube.

2) Run the Synopsys Operator on it.

Follow the directions as you normally would to install the Operator, and then install a Black Duck instance.  Make sure your cluster has at least enough memory to provision postgres, and then wait for at least 2 pods to show up, some may be in a state of `Pending`.

3) Export your YAML artifacts.

In your sandbox environment, collect your configuration information with the following command:
`kubectl get deployments,secrets,configmap -o yaml -n jason-test --export=true > createme.yaml` 

4) Import this configuration into your production cluster.

In your actual production cluster, run the following command:
`kubectl create -f createme.yaml`

5) Exec into your postgres pod, and run the following SQL create script in your postgres database:

```
CREATE DATABASE bds_hub owner blackduck ;
CREATE DATABASE bds_hub_report owner blackduck;
CREATE DATABASE bdio owner blackduck;

CREATE USER blackduck_user;

CREATE USER blackduck_reporter;

\c bds_hub
CREATE EXTENSION pgcrypto;
CREATE SCHEMA st AUTHORIZATION blackduck;
GRANT USAGE ON SCHEMA st TO blackduck_user ;
GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA st TO blackduck_user;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA st to blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA st GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON TABLES TO blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA st GRANT ALL PRIVILEGES ON SEQUENCES TO blackduck_user;

\c bds_hub_report
GRANT SELECT ON ALL TABLES IN SCHEMA public TO blackduck_reporter;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO blackduck_reporter;
GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA public TO blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT, INSERT, UPDATE, TRUNCATE, DELETE, REFERENCES ON TABLES TO blackduck_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON SEQUENCES TO blackduck_user;

\c bdio
GRANT ALL PRIVILEGES ON DATABASE bdio TO blackduck_user;
```
And finally, set passwords for your blackduck, and blackduck_users.  Replace the X's below with the default password you used when you installed the Operator.

```
ALTER USER blackduck SET PASSSWORD XXXXX
ALTER USER blackduck_user SET PASSSWORD XXXXX
```

