MeetUpPlanner is build in the backend with [[Azure Functions]], see folder 'MeetUpFunctions' in the repository. The frontend is build as  [ASP.NET Core Blazor](https://docs.microsoft.com/en-us/aspnet/core/blazor) WebAssembly application. The WebAssembly is [hosted with ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/webassembly?view=aspnetcore-3.1#hosted-deployment-with-aspnet-core).
This design allows using the functions app with any frontend, the WebAssembly is just one solution.

See [[Deployment]] for deployment instructions. Use a tool like Postman to test the functions. For all functions called per Http-request configure header x-functions-key with a valid function key (to be configured in Azure Functions App). The Content-Type of Http-Request should be application/json


