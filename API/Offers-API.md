## Offers API
The offers API is used to manage offers by volunteers to help with a request. The offers API provides a mechanism for the creator of the request and the volunteer to exchange notes and a mechanism for the creator to accept or reject the offer. All offers are associated with a single request (i.e., Request API, not an HTTP request). Therefore, the Offers API can be thought of as a subset of the Request API.

The Offers API uses the endpoint `/api/request/{requestId}/offers` to capture the Id of the _parent_ request for the offers.

### API calls

#### GET `/api/request/{requestId}/offers`
Returns an array of all offers to fulfill the request identified by `requestId`. The returned body will be an array of [Offer](#Offer) objects.

#### GET `/api/request/{requestId}/offers/{offerId}`
Returns the offer identified by `offerId` as an [Offer](#Offer) object.

#### POST `/api/request/{requestId}/offers`
Creates a new offer to help. The body must contain a [NewOffer](#NewOffer) object. New offers are created with the state `submitted`.
The response will be an [Offer](#Offer) object.

#### POST `/api/request/{requestId}/offers/{offerId}/accept`
Changes the state of the Offer to `accepted` or `rejected`. This can only be performed by the user that created the associated request identified by `requestId`. The body must contain a [AcceptRejectOffer](#AcceptRejectOffer) object.
The response will be an [Offer](#Offer) object.

#### GET `/api/request/{requestId}/offers/{offerId}/notes`
Returns the notes associated with an offer as an array of [Note](#Note) object.

#### POST `/api/request/{requestId}/offers/{offerId}/notes`
Creates a new note associated with the offer to help. The body must contain a [NewNote](#NewNote) object.
The response will be an [Note](#Note) object.


###Models
#### NewOffer
The `NewOffer` object contains information needed to create a new offer to help with a request.

|Property|Type|Description|
|--|--|--|
| volunteerUid | string | Uid of the user submitting the offer |
| description | string | Text indicating how the volunteer can help |

#### Offer
The `Offer` object contains information about an offer to help with a request.

|Property|Type|Description|
|--|--|--|
| offerId | string | Unique identifier of this offer |
| requestId | string | The unique identifier of the request associated with this offer |
| volunteerUid | string | Uid of the user submitting the offer |
| created | datetime | Timestamp indicating when the offer was submitted |
| state | enum | Indicates the state of the offer: <br>`submitted` - initial state of offer <br>`accepted` - user accepted offer <br>`rejected` - user rejected offer |
| description | string | Text indicating how the volunteer can help |
| acceptRejectReason | string | Text indicating why the creator of the request accepted or rejected the offer |
| notes | array | Array of [Note](#Note) objects associated with the offer |

#### AcceptRejectOffer
The `AcceptRejectOffer` object contains information used to either accept or reject an offer.

|Property|Type|Description|
|--|--|--|
| isAccepted | boolean | If true, the offer is accepted. otherwise it is rejected. |
| reason | string | Text indicating why the creator of the request accepted or rejected the offer |

#### NewNote
The `NewNote` object contains information needed to create a new note associated with an offer.

|Property|Type|Description|
|--|--|--|
| offerId| string | The unique identifier of the offer that this note is associated with |
| noteText | string | Text string of the note to be associated with the offer |

#### Note
The `Note` object contains information about messages exchanged between the creator of a request and the volunteer submitting an offer.

|Property|Type|Description|
|--|--|--|
| noteId| string | The unique identifier of this note |
| offerId| string | The unique identifier of the offer that this note is associated with |
| authorUid | string | The unique identifier of the user that created the note |
| created | datetime | Timestamp indicating when the note was created |
| noteText | string | Text string of the note to be associated with the offer |


