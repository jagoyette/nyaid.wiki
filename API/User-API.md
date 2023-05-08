## User API
The user API is used to obtain information about known users. This api does not manage user accounts. Users are authenticated via social network logins and the accounts are managed by their respective social login providers. Instead, this api provides access to information about users who have already authenticated through a social login provider.

The endpoint for all user API methods is `/api/user/`.

###API calls

#### GET `/api/user`
Returns information about the currently authenticated user. If the user has not authenticated, a response code of `401` (Unauthorized) will be returned. If successful, the returned body will be a [UserInfo](#UserInfo) object.

#### GET `/api/user/{uid}`
Returns information about the user with the given uid. If successful, the returned body will be a [UserInfo](#UserInfo) object.

#### GET `/api/user/all`
Returns an array of all known users in the system. If successful, the response will contain an array of [UserInfo](#UserInfo) objects.

###Models
The user API uses the following model classes:

####UserInfo
The `UserInfo` object contains information about a user that has authenticated with a social provider.

|Property|Type|Description|
|--|--|--|
| uid | string | A unique identifier for the user created by combining the provider name with the provider id|
| providerName| string | Name of the social provider. For example, `facebook`, `google`, `microsoftaccount`. |
| providerId| string | A user Id assigned by the provider |
| name | string | Name of the user|
| givenName | string | First or given name of user |
| surname| string | Last or surname of user|
| email| string | E-mail address of user |