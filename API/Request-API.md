## Request API
The request API is used to manage requests for help. The endpoint for the request API is `/api/request/`.

### Models
The request API uses the following model classes:

####RequestInfo
The `RequestInfo` object contains information about a request for aid.

|Property|Type|Description|
|--|--|--|
| requestId | string | A unique identifier for the request |
| creatorUid | string | Unique Id of the user that created the request |
| assignedUid | string | Unique Id of the user assigned to fulfill the request |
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

### API calls

#### GET `/request`
Returns an array of all request items. If successful, the returned body will be an array of [`RequestInfo`](#RequestInfo) objects.
```
[
  {
    "requestId": string,
    "creatorUid": string,
    "assignedUid": string,
    "name": string,
    "location": string,
    "phone": string,
    "description": string,
  },
  ...
]
```

#### GET `/request/{id}`
Returns detailed information for the request matching `id`. The returned body will have the following structure:
```
{
  "requestId": string,
  "name": string,
  "location": string,
  "phone": string,
  "description": string,
}
```

#### POST `/request`
Creates a new request. The body of the post must contain the following structure:
```
{
  "name": string,
  "location": string,
  "phone": string,
  "description": string,
}
```
This API will return a detailed request object that includes the requestId.

#### PUT `/request/{id}`
Update the request matching `id`. The body of the request must contain the following structure:
```
{
  "name": string,
  "location": string,
  "phone": string,
  "description": string,
}
```
This API will return the updated request object.

#### DELETE `/request/{id}`
Delete the request matching `id`. No body is returned.