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
* JSON snippet containing additional Parameters to include in build (deployParams.json)

There is a feature that when a given Service is selected that has platforms that will add an additional Build Pipeline, during the setup of the Build Pipeline, if deployParams.json is in the SubDirectory, it will be used to add more custom Build Variables.  For example, using the example from above.  If the appservice is selected, then if the web/appservice/deployParams.json exists in the repository., it would be used.

The format of deployParams.json is a JSON array without the surrounding square brackets [].  For example:

````json
"NamePrefix" : {
    "value": "NAMEPREFIX"
},
"ConnectedServiceName" : {
    "value": "CONNECTEDSERVICEID"
},
"DeployPlatform"  : {
    "value": "kubernetes"
},
"SubscriptionId" : {
    "value": "SUBSCRIPTIONID"
}
````
Look here for more information on Text Replacement:  [Build Variables and Text Replacement](Build-Variables-and-Text-Replacement)