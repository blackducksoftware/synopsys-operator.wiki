## Introduction

Note: The following is provided only for Black Duck instances **not** deployed with Synopsys Operator. See [[Installing Black Duck in Clusters not Running the Operator]] for details.

Heavy database loads (for example, OpsSight installations) can be hard to manage with a containerized database.  As load increases over time, there are a lot of database parameters that are tricky to manage and monitor from inside a container.  Although containers themselves are easily tuned in the same way that any Postgres instance is managed, many users wanting maximum performance prefer to use RDS, Cloud SQL, or an internal VM administered by their IT department for Black Duck's Postgres database. It is also easier to manage database backups for externally managed databases.

## Instructions

The following provides step-by-step instructions on how to configure Black Duck to use an external database service, using Amazon RDS "Aurora DB" as an example.  This can be used without loss of generality to migrate to any external Postgres.

#### Create the DB instance 

The external PostgreSQL instance needs to be initialized by creating users, databases, etc., and connection information must be provided to the _authentication_, _jobrunner_, _scan_, and _webapp_ and containers.

*  Login to AWS and under Services find and select RDS
*  Select the '**Launch DB** Instance' button
*  Select '**Amazon Aurora**' and near the bottom of this page select '**PostgreSQL-compatible**' radio buttton
*  On the Specify DB details page select the Class (or Size) of the instance (db.r3.2xlarge (8vcpu | 61Gi Ram)) is  recommended as a minimum RDS Instance size
*  Give the RDS a name (DB Instance Identifier)
*  Under **Master Username** enter '**blackduck**' - this is IMPORTANT!
*  Specify a password - remember this password as you'll need this later to connect to the DB - Click Next
*  Configure Advanced Settings: VPC and Subnet group: Do what's appropriate for your Organization
*  Public Accessibility = YES
*  Availability Zone: Choose what you prefer or your Organization uses
*  DB Cluster identifier - Let Amazon create this for you
*  Database Name = blackduck (or whatever you'd like)
*  Disable Encryption
*  Everything else on this page is Optional/up to you

#### Connect to the Aurora DB Instance

*  We recommend connecting to your Aurora RDS Instance using [pgAdmin4](https://www.pgadmin.org/)
*  Launch pgAdmin and select 'Add New Server' from the main pgAdmin screen
*  Give the connection a name and move to the Connection Tab.  Under Hostname/address enter in the Amazon Aurora RDS 'Endpoint'.  This 'endpoint' for your RDS is found under the 'Connect' section of the Instance details (from AWS open RDS >> Click/Select the Aurora RDS name, scroll down to 'Connect').  Endpoint name Example: hub47-aurora-jfs.XXXXXXXX.us-east-2.rds.amazonaws.com
*  Save the Configuration and double-click the name and connect to the DB
*  get and extract hub version X.X.X orchestration files from https://github.com/blackducksoftware/hub cd to the openshift directory

#### Populate the instance with data

*  On YUM based systems installing psql client is done like so: _yum install -y postgresql_
*  Run the 'external-postgres-init.pgsql' against your Aurora RDS instance
*  E.g. `psql -U blackduck -h hub47-aurora-jfs.XXXXXXXX.us-east-2.rds.amazonaws.com -p 5432 -f ./external-postgres-init.pgsql blackduck_hub_470`
*  If you're migrating to the external DB, then use `pg_dump` to dump your bds_hub database into the external aurora instance.  This could take a while.
*  You'll see the sql execute in the terminal so you can verify the file was executed
*  From the pdAdmin tool open the blackduck database, expand Login/Group Roles, right click on the blackduck_user and select 'Properties' >> Select the 'Definition' tab and enter a PASSWORD for blackduck_user
*  Do the exact same steps ^^^ for user blackduck_reporter ^^^

One nice thing about Black Duck's config maps is that you can use them to 'hot swap' over to a new database easily.

####  Configuring your Black Duck YAMLs to connect to the Aurora DB

*  Even though the instructions discuss editing the YAML file in the Kubernetes directory, they are applicable to OpenShift as well.
*  Edit/vi/vim the file _**1-cm-hub.yml**_ and under **HUB_POSTGRES_HOST** change '_postgres_' to be your Aurora RDS Endpoint (e.g. _hub47-aurora-jfs.XXXXXXXX.us-east-2.rds.amazonaws.com_), leave all other settings **as is** UNLESS you've specified a different PORT than '5432'
*  Save the file and exit

####  Inject database secrets

*  In OpenShift we utilize OpenShift Secrets to store and pass credentials to the database.  You can create a Secret using the following command.  Modify the command to meet your actual passwords and namespace your Black Duck Powered by Synopsys Hub is running in within your OpenShift cluster (the -n option below):
*  `oc create secret generic db-creds --from-literal=blackduck=blackduck123! --from-literal=blackduck_user=blackduck123! -n myusername`
*  In the case where your Black Duck containers were already running and you're switching from a local DB to a remote DB you'll need to:
1. Stop all the running Black Duck pods (in deployments, scale down each deployment to 0)
1. Delete the existing Secret with the command `oc delete secret db-creds`
1. Reload the new Secret with the new/updated Secrets running the `oc create secret` command from above ^ ^ ^
1. Edit the ConfigMap named 'hub-db-config' updating the HUB_POSTGRES_HOST from 'postgres' to your Amazon Aurora RDS.  You do this by opening the ConfigMap, selecting the 'Actions' dropdown and selecting Edit YAML, and add your Aurora RDS in the place of 'postgres'
1. Go back to Deployments and Open the latest Deployment for each Hub POD and click/scale up 1 POD each
