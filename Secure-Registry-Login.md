## Secure Registry Login

The secure registries do not accept the auto-generated dockercfg secret type. A generic file-based secret must be created using the generated file from a docker login command.

* Docker login to the Red Hat Customer Portal (Container Registry)
  ```
  docker login -u <customer_id> <secure_registry>
  ```
  Note: If your secure registry is the Red Hat Container Catalog, then the customer_id is your Red Hat Customer Portal User ID, and the secure_registry is "registry.connect.redhat.com".

* The above command will prompt for the password. Provide the password and hit enter and make sure that a "Login Succeeded" message displays in the console.

Once the Docker login is successful, your Docker registry will be added to the Docker configuration. You can verify this by opening the ".docker/config.json" file, which should exist your user directory.
  ```
  {
        "auths": {
                "<your secure registry>": {
                        "auth": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                }
        }
  }
  ```

