# Collection of Notes regarding API v2
* Use API versioning!

## New API endpoints

## Changes to old API endpoints
- Results gathered from multiple resolvers/realms should be grouped to allow i.e. to notify about failing resolvers without failing the complete request
- The transaction id (state) should be a `UUID(4)`, possibly with a prefix to avoid extra lookups

## Response format
- Which data should the response contain
