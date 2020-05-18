# API
This section of the wiki will provide documentation of the API that we use to communicate between the back end and from end. The endpoint for the API is `/api`. All API paths below are relative to this endpoint

## Request API
The request API is used to manage requests for help.

#### GET `/request`
Returns an array of all request items. The returned body will have the following structure:
```
[
  {
    "requestId": string,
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
