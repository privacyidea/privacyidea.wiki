# Stats Endpoint /stats

the /stats endpoint described here is different from the statistics approach in [concept: statistics](https://github.com/privacyidea/privacyidea/wiki/concept%3A-statistics). It may be extended towards more complicated statistics as discussed in the mentioned article, but first of all it should deliver simple statistics information about tokens, users and configuration of the privacyIDEA Server.

This concept can be realized using the /search endpoint as discussed in [[concept: index search]].

### 1. Tokens
  * total
  * per type
  * per realm
  * orphaned (expensive)
  * not used since x days
  * with specific tokeninfo
### 2. Users
  * with token
  * without token (expensive)
  * cached users
  * per realm
### 3. Policies
  * active / inactive
### 4. Events
  * active / inactive
### 5. Authentications (from Audit)
  * last auth
  * successful / unsuccessful in last 1h
  * per client (needs policy)
  * per realm
### 6. Subscriptions
  * users with token / allowed by subscription
  * validity

## Design

/stats could fetch the information on request time or have a daemon process fetch them regularly and store them in the database. For easy tasks such the ones listed here, a live fetching probably makes more sense. The only thing that is more expensive are the user statistics, since users need to be resolved for this.