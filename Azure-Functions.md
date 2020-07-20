The backend is implemented with Azure Functions and Cosmos DB as data layer. To create an OpenApi/Swagger description of the interface library [Aliencube.AzureFunctions.Extensions](https://github.com/aliencube/AzureFunctions.Extensions) is used. After installing the Azure Functions (see [[Deployment]]) the following links will render the descriptions:
* Swagger UI: ``https://<functionsapp>.azurewebsites.net/api/swagger/ui?code=<api-key>``
* Open Api V2: ``https://<functionsapp>.azurewebsites.net/api/openapi/v2.json?code=<api-key>``
* Open Api V3: ``https://<functionsapp>.azurewebsites.net/api/openapi/v3.json?code=<api-key>``
* Swagger: ``https://<functionsapp>.azurewebsites.net/api/swagger.json?code=<api-key>``


