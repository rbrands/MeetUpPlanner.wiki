Follow these instructions to deploy the functions to Azure Functions:

* Use Visual Studio 2019 Version 16.0 or above 
* Create a Azure Function App. You might create the Function App following a Consumption Plan or inside an App Service Plan. If you have already an App Service Plan in place this option is probably the best for you. The Function App must be configured to run on Windows and using .NET stack.
* From Visual Studio publish the project to the Function App created before.

The following application settings ared used:
* COSMOS_DB_CONNECTION_STRING- Connection to access Cosmos DB
* COSMOS_DB_DATABASE - Cosmos DB database, e.g. "meetupplannerdb"
* COSMOS_DB_CONTAINER - Cosmos DB collection, e.g. "myclub"
