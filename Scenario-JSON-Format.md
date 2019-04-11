A Scenario defines an integrated system of Azure Services, Build Pipelines (YAML) with corresponding public Git repositories, and Load Tests.  There are 4 major parts of a Scenario:

### InfrastructureLocation
Defines the Git repository, branch, and the path to the Build Pipeline YAML that will provision the majority of the selected infrastructure:

```json
    "InfrastructureLocation": {
        "Repo": "https://github.com/andywahr/contosotravel-web.git",
        "Branch": "master",
        "BuildYaml": "build.yaml"
    }
```

***

### LoadTest
Defines the Git repository, branch, and the path to the Build Pipeline YAML that will setup and execute your LoadTests:

```json
    "LoadTest": {
        "Repo": "https://github.com/andywahr/contosotravel-web.git",
        "Branch": "master",
        "BuildYaml": "loadTestBuild.yaml"
    }
```

***

### DevOpsPlugins
Array of Plugins (extra Tasks you imported into your pipelines) that need to be installed in the target Azure DevOps organization to support the build.  
```json
    "DevOpsPlugins": [
        {
            "Publisher": "qetza",
            "Id": "replacetokens",
            "Version": "3.1.0"
        }
    ]
```
To find out the details of Plugins installed you can look at a task that comes from a Plugin like this one.:

```yaml
  - task: qetza.replacetokens.replacetokens-task.replacetokens@3
    displayName: 'Replace tokens in override.tf'
    inputs:
      rootDirectory: $(Build.sourcesDirectory)
      targetFiles: override.tf
````
Then go to login to your Azure DevOps organization, for example "BillyJoe".  Once your browser loads a page in your Azure DevOps organization, navigate to: 

**https://extmgmt.dev.azure.com/BillyJoe/_apis/ExtensionManagement/InstalledExtensions**

This will return a JSON formatted array of extension.  Search for the last part of the task name, in this example search for replacetokens and you map:
* extensionId in found document to Id in the DevOpsPlugin
* publisherId in found document to Publisher in the DevOpsPlugin
* version in found document to Version in the DevOpsPlugin

````json
 {
        "extensionId": "replacetokens",
        "extensionName": "Replace Tokens",
        "publisherId": "qetza",
        "publisherName": "Guillaume Rouchon",
        "version": "3.1.0",
        "registrationId": "04d40dff-641f-494a-bb3e-347eaded1781",
        "manifestVersion": 1.0,
        "baseUri": "https://qetza.gallerycdn.vsassets.io/extensions/qetza/replacetokens/3.1.0/1551964222834",
        "fallbackBaseUri": "https://qetza.gallery.vsassets.io/_apis/public/gallery/publisher/qetza/extension/replacetokens/3.1.0/assetbyname",
        "scopes": [],
        "contributions": [{
            "id": "qetza.replacetokens.replacetokens-task",
            "type": "ms.vss-distributed-task.task",
            "targets": ["ms.vss-distributed-task.tasks"],
            "properties": {
                "name": "task",
                "::Attributes": 16,
                "::Version": "3.1.0"
            },
            "constraints": [{
                "name": "ExtensionLicensed",
                "properties": {
                    "extensionId": "qetza.replacetokens"
                }
            }],
            "restrictedTo": ["member"]
        }],
        "installState": {
            "flags": "none",
            "lastUpdated": "2019-04-11T03:42:08.113Z"
        },
        "contributionTypes": [],
        "lastPublished": "2019-03-07T13:10:22.803Z",
        "files": []
    }
````
***
### Categories
A Category is a logical slice of a Scenario, containing a list of Services (think individual App Services), with each Service potentially listing one to many Platforms (i.e. .Net, Node JS, Java, etc..).  For example, in a 3 Tier Web Application, you would have a Web Category, a Service Category, and a Database Category.  The Web Category would consist of App Service, AKS, and IaaS.  And each of those Services would support .Net Core and Node JS as Platforms.  

#### Category 
A Category is a grouping of Azure Services that be deployed to build out the Scenario.  A Category can require either *All* Services, *Any* (zero to many) Services, or *One* Service.  It's important that the Id property is all lowercase and is unique.  An example of a Category:
````json
    {
       "Title": "Web",
       "Id": "web",
       "Choose": "One",
       "Services": []
    }
````
#### Service
A Service defines a specific Azure Service to be added.  It's important that the Id property is all lowercase and is unique.  That Id will be used as parameters passed to your Build Pipelines as Variables to transmit the configuration to end provisioning technology (ARM, Terraform, etc..)  A Service refers to a transparent 75px PNG for Image, and can be enabled/disabled by setting IsAvailable.  Here is an Example:
````json
    {
        "Title": "Web Site (IaaS)",
        "Id": "websiteiaas",
        "Image": "vm.png",
        "IsAvailable": false
    }
````
#### Platform
A platform is a definition of a Code Repository and Build Pipeline YAML that is used to configure/deploy to a given Service (aka the Code for a Web Site).  It's important that the Id property is all lowercase and is unique.  A Platform can depend on a Service and be available to be picked if that Service is selected or not able to be picked if its dependency isn't selected.  A specific example, if the user can pick HTTP Load balancer or Service Bus to communicate from Web to Service, the Service Platforms can declare "I'm available if Service Bus is selected":
````json
    {
        "Title": ".Net Core",
        "DependsOn": "servicebus",
        "Id": "servicescoreservicebus",
        "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
        "Branch": "master",
        "BuildYaml": "src/services-core-serviceBus-build.yaml"
    },
    {
        "Title": ".Net Core",
        "DependsOn": "eventgrid",
        "Id": "servicescoreeventgrid",
        "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
        "Branch": "master",
        "BuildYaml": "src/services-core-eventGrid-build.yaml"
    },
    {
        "Title": ".Net Core",
        "DependsOn": "http",
        "Id": "servicescorehttp",
        "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
        "Branch": "master",
        "BuildYaml": "src/services-core-eventGrid-build.yaml"
    }
````

When you put it call together:

````json
      {
            "Title": "Backend",
            "Id": "backend",
            "Choose": "One",
            "Services": [
                {
                    "Title": "Functions",
                    "Id": "functions",
                    "Image": "functions.png",
                    "IsAvailable": true,
                    "Platforms": [
                        {
                            "Title": ".Net Core",
                            "DependsOn": "servicebus",
                            "Id": "servicescoreservicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-serviceBus-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "DependsOn": "eventgrid",
                            "Id": "servicescoreeventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-eventGrid-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "DependsOn": "http",
                            "Id": "servicescorehttp",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-eventGrid-build.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "DependsOn": "servicebus",
                            "Id": "servicesnodeservicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "services-nodejs-serviceBus.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "DependsOn": "eventgrid",
                            "Id": "servicesnodeeventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "services-nodejs-eventGrid.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "DependsOn": "http",
                            "Id": "servicesnodehttp",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "services-nodejs-eventGrid.yaml"
                        }
                    ]
                },
                {
                    "Title": "Kubernetes",
                    "Id": "kubernetes",
                    "Image": "kubernetes.png",
                    "IsAvailable": true,
                    "Platforms": [
                        {
                            "Title": ".Net Core",
                            "Id": "servicescorekubeservicebus",
                            "DependsOn": "servicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-kubernetes-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "Id": "servicescorekubeservicebus",
                            "DependsOn": "eventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-kubernetes-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "Id": "servicescorekubeservicebus",
                            "DependsOn": "http",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-kubernetes-build.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "Id": "servicesnodekubeservicebus",
                            "DependsOn": "servicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "/build-services-container.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "Id": "servicesnodekubeservicebus",
                            "DependsOn": "eventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "/build-services-container.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "Id": "servicesnodekubeservicebus",
                            "DependsOn": "http",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "/build-services-container.yaml"
                        }
                    ]
                },
                {
                    "Title": "Services (IaaS)",
                    "Id": "servicesiaas",
                    "Image": "vm.png"
                },
                {
                    "Title": "Service Fabric",
                    "Id": "servicesservicefabric",
                    "Image": "service-fabric.png"
                }
            ]
        {
            "Title": "Backend",
            "Id": "backend",
            "Choose": "One",
            "Services": [
                {
                    "Title": "Functions",
                    "Id": "functions",
                    "Image": "functions.png",
                    "IsAvailable": true,
                    "Platforms": [
                        {
                            "Title": ".Net Core",
                            "DependsOn": "servicebus",
                            "Id": "servicescoreservicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-serviceBus-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "DependsOn": "eventgrid",
                            "Id": "servicescoreeventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-eventGrid-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "DependsOn": "http",
                            "Id": "servicescorehttp",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-eventGrid-build.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "DependsOn": "servicebus",
                            "Id": "servicesnodeservicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "services-nodejs-serviceBus.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "DependsOn": "eventgrid",
                            "Id": "servicesnodeeventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "services-nodejs-eventGrid.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "DependsOn": "http",
                            "Id": "servicesnodehttp",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "services-nodejs-eventGrid.yaml"
                        }
                    ]
                },
                {
                    "Title": "Kubernetes",
                    "Id": "kubernetes",
                    "Image": "kubernetes.png",
                    "IsAvailable": true,
                    "Platforms": [
                        {
                            "Title": ".Net Core",
                            "Id": "servicescorekubeservicebus",
                            "DependsOn": "servicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-kubernetes-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "Id": "servicescorekubeservicebus",
                            "DependsOn": "eventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-kubernetes-build.yaml"
                        },
                        {
                            "Title": ".Net Core",
                            "Id": "servicescorekubeservicebus",
                            "DependsOn": "http",
                            "Repo": "https://github.com/andywahr/contosotravel-web-dotnet.git",
                            "Branch": "master",
                            "BuildYaml": "src/services-core-kubernetes-build.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "Id": "servicesnodekubeservicebus",
                            "DependsOn": "servicebus",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "/build-services-container.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "Id": "servicesnodekubeservicebus",
                            "DependsOn": "eventgrid",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "/build-services-container.yaml"
                        },
                        {
                            "Title": "Node JS",
                            "Id": "servicesnodekubeservicebus",
                            "DependsOn": "http",
                            "Repo": "https://github.com/andywahr/contosotravel-web-nodejs.git",
                            "Branch": "master",
                            "BuildYaml": "/build-services-container.yaml"
                        }
                    ]
                },
                {
                    "Title": "Services (IaaS)",
                    "Id": "servicesiaas",
                    "Image": "vm.png"
                },
                {
                    "Title": "Service Fabric",
                    "Id": "servicesservicefabric",
                    "Image": "service-fabric.png"
                }
            ]
        }
````
#### Special Categories
There are 2 "special" categories, meaning the Arkhitekton Portal treats them a little different:
1.  Base - The Services that are always there (Storage, Network, etc..) Should be Choose = All
2.  Optional - The Services that are add-ons or not essential to the core Scenario.  Should be Choose = Any.  Think of bolting on Analytics at the tail of an shopping website Scenario.  It's not absolutely required to demonstrate a running website, but is a great story to tell.