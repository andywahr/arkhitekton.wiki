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

### LoadTest
Defines the Git repository, branch, and the path to the Build Pipeline YAML that will setup and execute your LoadTests:

```json
    "LoadTest": {
        "Repo": "https://github.com/andywahr/contosotravel-web.git",
        "Branch": "master",
        "BuildYaml": "loadTestBuild.yaml"
    }
```

### DevOpsPlugins
Array of Plugins (extra Tasks you imported into your pipelines) that need to be installed in the target Azure DevOps organization to support the build.  
```json
    "DevOpsPlugins": [
        {
            "Publisher": "qetza",
            "Id": "replacetokens",
            "Version": "3"
        }
    ]
```
To find out the details of Plugins installed, when you look at the YAML for a build and hte name of the task :

```yaml
  - task: qetza.replacetokens.replacetokens-task.replacetokens@3
    displayName: 'Replace tokens in override.tf'
    inputs:
      rootDirectory: $(Build.sourcesDirectory)
      targetFiles: override.tf
````


https://extmgmt.dev.azure.com/andywahrtest2/_apis/ExtensionManagement/InstalledExtensions