# Authentication
The application is protected by user authentication. The process of authenticating users is handled externally by the hosting platform (Azure App Services). Therefore, the application will only run with proper authentication when it is executed from the cloud.

## Local development
In order to develop and test the app locally, developers must be able to act as an authenticated user. When the application is run under the `Development` environment, it configures the authentication middleware to use a local file for authentication. Developers will need to create their own local file to act as an authenticated user.

This is achieved by first logging in to the hosted site (i.e., https://nyaid.azurewebsites.net) , then obtaining your access token and deploying it locally so the local instance of the app can use it for authenticating calls.

1. Log in to the production site (https://nyaid.azurewebsites.net) using any social provider.
1. Navigate to the following url after a successful login: https://nyaid.azurewebsites.net/.auth/me
1. The response should be a JSON string containing your access token. Download or copy this string.
1. Save the JSON string to a file on the local system under the folder `wwwroot` named `/.auth/me.json`. Note the period (.) before the folder called `auth`. You will have to create this folder if it does not already exist.
