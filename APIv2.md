# Collection of Notes regarding API v2
* Use API versioning!

## New API endpoints

## Changes to old API endpoints
- Results gathered from multiple resolvers/realms should be grouped to allow i.e. to notify about failing resolvers without failing the complete request
- The transaction id (state) should be a `UUID(4)`, possibly with a prefix to avoid extra lookups
- Only one (or set of) endpoint(s) for authentication. Currently, /auth and /validate/check share the same code mostly. If it is about returning a jwt, when starting the authentication, the client can indicate if a jwt is required on success or not.

## Response format
- Which data should the response contain
