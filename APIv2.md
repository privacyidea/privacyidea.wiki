# Collection of Notes regarding API v2
* Use API versioning!
* Use HTTP status codes correctly!
* Use string error codes instead of integers for API responses. integers for database use.

## New API endpoints
- Management endpoints can do operations on a collection, e.g. unassign/delete a number of tokens by their serial.
 The return value should look like this `{"count_success": 5, "failed": [serial1], "unauthorized":[]}`
- Retrieval endpoints should allow multiple values for filters in the form of `/api/objects?type=type1&type=type2&type=type3`

## Changes to old API endpoints
- Results gathered from multiple resolvers/realms should be grouped to allow i.e. to notify about failing resolvers without failing the complete request
- The transaction id (state) should be a `UUID(4)`, possibly with a prefix to avoid extra lookups
- Only one (or set of) endpoint(s) for authentication. Currently, /auth and /validate/check share the same code mostly. If it is about returning a jwt, when starting the authentication, the client can indicate if a jwt is required on success or not.

- Failed authentications return status code 401.

- creating policy returns "strange" value in "value".
- Check which parameters should be able to take both a single value and a list value, and make uniform handling of those. example: currently its ``type`` and ``type_list`` for list param (added later) for /token/ or /container/. Should be just ``types`` which can process both.

## Response format
- Unified format for bulk operations as stated above
