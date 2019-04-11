Arkhitekton's Scenario system allows you to describe the logical breakdown of a complicated, integrated solution, with some basic behavioral markers to make the selection easier for an end user.

When a user selects a Scenario, they are also required to provide a few more pieces of information:
* Azure Subscription - Then need to be Owner 
* Azure DevOps Organization - Need to have the ability to Create Projects and Administer them
* Azure Region
* 8 character Name Prefix (used in naming resources)
* Service Principal - This is specified one time in their Profile. 

After selecting the various Services and Platforms and entering the above information, Arkhitekton then starts the Prep phase:
* Create a Resource Group in the Subscription (named rg-<NamePrefix>), adding the Service Principal as Owner
* Create a new Project in Azure DevOps under the Organization (named <Scenario Name> - <NamePrefix>)
* If the InfrastructureLocation section is specified, a Build is created referring to the appropriate Build YAML
* If the LoadTest section is specified, a Build is created referring to the appropriate Build YAML
* For each selected Platform in a selected Service, a Build is created referring to the appropriate Build YAML
* A Container is created in a central Storage account, granting the Service Principal Blob Contributor access to copy Build logs to.  This is used to transmit output information from a specific users Build back to the Arkhitekton Portal (processed via Blob Trigger in a function).

After the Scenario is "Prepped", a link is provided to go to the Deployment Info/Details.  There a list of instructions is presented to the user on how to link the Build's and modify such that the Service Connection to Azure in Azure DevOps is validated. Once [Release Pipelines as YAML](https://dev.azure.com/mseng/Azure%20DevOps%20Roadmap/_workitems/edit/1364226) is available and there is no longer a hard requirement to save a change to a Pipeline in the UI to [validate the Service Connection](https://aka.ms/yamlauthz), this will be automated.

The heavy lifting is then done by the Build Pipelines.  When a user goes to either the "Deployed" list of Scenarios they created or link directly to a detail, Arkhitekton does query the statuses of the associated Build Definitions.  This is also a great way for folks to go explore and see Azure DevOps in action ;).