Currently there is an assumed directory structure for the Repository housing the Infrastructure and related files (extra Build Parameter files).  Let's say your Scenario has something like this:

````
 Category - Web (Id web)
     Service - App Service (Id appservice)
     Service - Kubernetes (Id kuberentes)
     Service - Iaas VM's (Id iaas)
````
The corresponding directory structure should be:
````
 Directory - web
     SubDirectory - appservice
     SubDirectory - kuberenetes
     SubDirectory - iaas
````
In that directory would be things such as:
* ARM template(s)
* Terraform main.tf (used as a module)
* JSON snippet containing additional Parameters to include in buildrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrrr

THheeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeer