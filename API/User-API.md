## User API
The user API is used to obtain information about known users. This api does not manage user accounts. Users are authenticated via social network logins and the accounts are managed by their respective social login providers. Instead, this api provides access to information about users who have already authenticated through a social login provider.

The endpoint for all request API methods is `/api/user/`.

###API calls

#### GET `/api/user`
Returns an array of all request items. If successful, the returned body will be an array of [RequestInfo](#RequestInfo) objects.

#### GET `/api/user/all`
Returns detailed information for the request matching `id`. The returned body will be a [RequestInfo](#RequestInfo) object.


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