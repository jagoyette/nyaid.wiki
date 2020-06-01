## Offers API
The offers API is used to manage offers by volunteers to help with a request. All offers are associated with a single request. The offers API provides a mechanism for the creator of the request and the volunteer to exchange messages and a mechanism for the creator to accept or reject the offer. The endpoint for all offers API methods is `/api/request/:requestId/offers`.

###API calls

#### GET `/api/request/{requestId}/offers`
Returns an array of all offers to fulfill the request identified by `requestId`. If successful, the returned body will be an array of [Offer](#Offer) objects.

###Models
####Offer
The `Offer` object contains information about an offer to help with a request.

|Property|Type|Description|
|--|--|--|
| offerId | string | Unique identifier of this offer |
| requestId | string | The unique identifier of the request associated with this offer |
| volunteerUid | string | Uid of the user submitting the offer |
| created | datetime | Timestamp indicating when the offer was submitted |
| state | enum | Indicates the state of the offer: <br>`submitted` - initial state of offer <br>`accepted` - user accepted offer <br>`rejected` - user rejected offer |
| offerDescription | string | Text indicating how the volunteer can help |
| acceptRejectReason | string | Text indicating why the creator of the request accepted or rejected the offer |
| notes | array | Array of [Note](#Note) objects associated with the offer |

####Note
The `Note` object contains information about messages exchanged between the creator of a request and the volunteer submitting an offer.

|Property|Type|Description|
|--|--|--|
| noteId| string | The unique identifier of this note |
| offerId| string | The unique identifier of the offer that this note is associated with |
| authorUid | string | The unique identifier of the user that created the note |
| created | datetime | Timestamp indicating when the note was created |
| note | string | Text string of the note to be associated with the offer |


