## Request API
The request API is used to manage requests for help. The endpoint for all request API methods is `/api/request/`.

###API calls

#### GET `/api/request`
Returns an array of all open request items. If successful, the returned body will be an array of [RequestInfo](#RequestInfo) objects.

This API supports the following query parameters for filtering the results prior to returning the array.
 - `creatorUid` may be supplied with a user Uid to filter the response to contain only requests created by a user.
 - `assignedUid` may be supplied with a user Uid to filter the response to contain only requests assigned to a user.
 - `stateFilter` may be used to filter the response to contain only requests in the supplied state. By default, the API filters the response to include only open requests. This parameter may be set to another state or set to `all` to return all requests.

For example, `GET /api/request?creatorUid="facebook-123"` will filter the response for all requests created by a user with the Uid of `facebook-123`.

In another example, `GET /api/request?stateFilter=all` will return all requests no matter what state they are in.

#### GET `/api/request/{id}`
Returns detailed information for the request matching `id`. The returned body will be a [RequestInfo](#RequestInfo) object.


#### POST `/api/request`
Creates a new request. 
The body of the post must contain a [NewRequestInfo](#NewRequestInfo) object. If successful, the newly created [RequestInfo](#RequestInfo) objects will be returned in the response body.

#### PUT `/api/request/{id}`
Update the request matching `id`. 
The body of the post must contain a [NewRequestInfo](#NewRequestInfo) object. If successful, the updated [RequestInfo](#RequestInfo) object will be returned in the response body.

#### DELETE `/api/request/{id}`
Delete the request matching `id`. No body is returned.

#### POST `/api/request/{id}/close`
Closes the request matching `id`. This will change the state of the request to `closed`.
The body of the post should be empty. If successful, the updated [RequestInfo](#RequestInfo) object will be returned in the response body.

###Models
The request API uses the following model classes:

####RequestInfo
The `RequestInfo` object contains information about a request for aid.

|Property|Type|Description|
|--|--|--|
| requestId | string | A unique identifier for the request |
| creatorUid | string | Unique Id of the user that created the request |
| assignedUid | string | Unique Id of the user assigned to fulfill the request |
| state | enum | Indicates the state of the request: <br>`open` - initial state of request<br>`inProcess` - request is being fulfilled <br>`closed` - request is closed |
| name | string | Name of the user submitting the request |
| location | string | Free text describing the location where aid is needed |
| phone | string | Phone number to contact individual in need of aid |
| description | string | Free text description of the kind of aid that is needed |


####NewRequestInfo
The `NewRequestInfo` object is used when creating or updating a request

|Property|Type|Description|
|--|--|--|
| name | string | Name of the user submitting the request |
| location | string | Free text describing the location where aid is needed |
| phone | string | Phone number to contact individual in need of aid |
| description | string | Free text description of the kind of aid that is needed |
