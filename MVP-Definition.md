# Minimum Viable Product (MVP)
This page contains the minimum set of features required for the initial version of this product.

## Features
1. User Login
The product depends on users who submit requests and users helping to fulfill requests. We need a way for users to be identified and trusted on the network. The application should provide authentication and require users to register for an account and login in order to use the service. Users may register and login via the following social networks:

      - Facebook
      - Google
      - Microsoft

1. Submit a request
Users must be able to submit a request for help. The request should contain at least the following:
   1. The name of the user
   1. A detailed description of the request
   1. The location for where help is needed
   1. A phone number to contact the user

1. Search for requests
Users must be able to search for requests. They should be able to query based on location and/or request content.
   1. A location and a radius can be provided for the query. For example, show me requests within 5 miles of my location. _Note that this feature requires access to Geocoding and Maps APIs and may not be reasonable to achieve for free._
   2. A general text string can be used to query for requests containing phrases.

1. Assigning requests
When a user (volunteer) finds a request that they want to help with, there should be a process available to assign it to them.
    1. The volunteer submits an offer to help in which a free form text field is available to them to describe how they can help.
    1. The user who submitted the help request receives a notification and can review the offer to help.
    1. The user who submitted the help request can accept or reject the offer.
    1. Once accepted, the request is assigned to the volunteer.
    1. Accepted requests no longer appear on the list of open requests.

1. Fulfilling a request
When a request is assigned to a volunteer, the following means of communication should be available to the volunteer and the original user who submitted the request.
    1. The volunteer and the original user who submitted the request may continue to communicate via the application using notifications or comments linked to the original request.  
    1. The contact details (email and phone) are made available so that the users may communicate _offline_ outside the application.

1. Closing requests
When a request for help has been satisfied, the user that created the request can close it.

1. Update a requests
The user that created a request should be able to change the data associated with a request.

1. Feedback
After a _transaction_ is completed, consisting of a request for aid and a volunteer that completes the request, both the requester and the volunteer should be able to provide feedback and ratings of the other user.