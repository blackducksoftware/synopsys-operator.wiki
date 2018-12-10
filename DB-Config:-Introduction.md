## Introduction

Your Black Duck instance stores data in a PostgreSQL database. By default, this database data is stored in an underlying cluster "emptyDir." In this case, data could be lost if the PostgreSQL container is stopped and restarted.

For temporary installations, evaluations, proof-of-concepts, and non-production deployments, having no persistent DB storage ("emptyDir") should suffice.  This is the simplest configuration, and also has good performance and reliability. This configuration minimizes the likelihood that the Black Duck server fails because a persistent volume failed. Even if the Black Duck Postgres database container is lost, annotations and labels will persist in the cluster. 

For efficiency, it's best to start using Black Duck, prototype your workflow, and learn how it works before diving into persistence issues.

## Persistent storage

To avoid loss of data when the DB container restarts, you can do one of three things:
* configure periodic database backups to a persistent volume
* configure persistent storage (persistent volume claim) for the PostgreSQL container
* use an external database (e.g., Amazon RDS)

Periodic database backups provide the same high performance as the previous option (no persistent storage), but with the ability to restore the Postgres database in the event the database container is lost.  This option is discussed in the topic [[DB Config: DB Backups]].

Using a persistent volume provides immediate recovery in the event the database container is lost.  The cost is potentially reduced performance, and also, the need to properly configure and maintain the persistent volume claim. This option is discussed in the topic [[DB Config: Persistent Storage]].

Configuration of an external database is discussed in the topic [[DB Config: External Databases]].

Note: Deploying Black Duck instances with persistent volumes for Postgres or with external databases is not supported by Synopsys Operator.  See the [[Installing Black Duck in Clusters not Running the Operator]] page for details.