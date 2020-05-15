## Tech Stack
The project is using `ASP.Net Core` for the back end web service and `Angular` for the front end web client. The web client will communicate with the back end via HTTP Rest service calls.

## IDE / Editors
We recommend either Visual Studio 2019 or VS Code for your development environment. If you are using Visual Studio, a few convenient launch / debugging profiles have been added to the project. These profiles can be used to make it easier to develop a section of the project depending on whether you are working on the front end or back end. 

Here are the profiles you will see in Visual Studio

1. NYAidWebApp
This is the default profile created by the VS wizard. When you build or launch this profile, Visual Studio will build both the back end web service and the front end Angular web app. Compilation times are long with this profile, primarily because VS will need to restore all the NPM modules and rebuild the Angular client each time. To enable a better developer experience, addition profiles below may be used.

1. NYAidWebApp - No SPA
This profile will build and run only the back end service. No SPA (Single Page Application) will be generated or used. This profile is recommended for developers working on the back end only. You can develop REST endpoints and use [Postman](https://www.postman.com/) to test the API.

1. NYAidWebApp - External SPA
This profile will build only the back end web service, but when it runs it expects the Angular SPA application to be available locally at http://localhost:4200. This is the address Angular uses when the `ng serve` command is used. This configuration is recommended for developers working on the front end only. This way you can run `ng serve` as usual to serve the Angular App and make changes to the code and let it recompile. The web service should be run from Visual Studio using this profile.

