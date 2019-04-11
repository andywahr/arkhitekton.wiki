Currently there is a simple text replacement for deployParams.json that will inject the contextual value (selected or preconfigured) and then add extra Variables to deployed Pipeline.  Here is a list of replacements:

* DEVOPSTEAMNAME - Azure DevOps Organization
* PROJECTID - Azure DevOps Id's for new Project
* PROJECTNAME - Azure DevOps Name for new Project
* BUILDDEFINITIONID = Azure DevOps Build Definition Id
* NAMEPREFIX - Entered Name Prefix
* RESOURCEGROUP - New Resource Group
* SUBSCRIPTIONID - Selected Subscription Id
* SUBSCRIPTIONNAME - Selected Subscription Name
* TENANTID - User's Tenant Id
* CONNECTEDSERVICEID - Id for Connected Service to use to auth against Azure
* AGENCYPOOLID - Azure DevOps Id for the Agency Pool
* GITREPORTID - Imported Repo's Id
* GITREPORTNAME - Imported Repo's Name
* GITREPOURL - Imported Repo's Url
* PROFILENAME - User's AD Display Name
* PROFILEID - User's user name
* PROFILEEMAIL - User's email
* PATHTOYAML - Path to the Build Yaml
* APPTYPE - Service Id, such as iaas or appservice
* BUILDVARIABLES - Additional Build Parameters processed from deployParams.json
* DEPLOYTARGET - Display name