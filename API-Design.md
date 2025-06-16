## Endpoints
The Vivantio API is exposed via a number of different endpoints corresponding to the different areas of Vivantio:
* Article
* Asset
* Caller
* Client
* Location
* Ticket

Common/shared functionality is provided at the Configuration endpoint.

## RPC vs REST
As Vivantio is a process driven application we have adopted an RPC-style API, rather than REST - you'll find that methods available within the API correspond to the processes you see on screen in Vivantio.

## Update Behaviour
It is crucial to understand how Update endpoints work to avoid losing data. The Vivantio API Update methods work in a similar way to the way the REST PUT method works, ie the whole object needs sending, with every field populated with either an existing or changed value. The Vivantio API Update methods do **NOT** currently support updating individual fields in the way that the PATCH method does.

## Business Logic is Preserved
Please note that the API cannot circumvent the underlying business logic, and as a general rule if something isn't possible in the UI it won't be possible in the API. 

## Error Handling
If an API call is successfully received but the operation then fails, a JSON response is passed back with a `"Successful": false` property and an `"ErrorMessages"` array property with details of the error.