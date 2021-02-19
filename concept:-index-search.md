# Index Search

privacyIDEA should get a searchbar on the dashboard to enable the admins to quickly find information within privacyIDEA. The most prominent types of information are Tokens and Users.
For tokens the user would like to not search only by serial, but maybe also by description, some tokeninfo or rollout state - we do not know exactly and implementing this would involve lots of database queries and lots of additional logics within privacyIDEA.
Users have to be resolved to be searched. Even with quick Resolver connections, this can take unbearingly long.

To overcome these issues, privacyIDEA could provide interfaces to one or two search providers like elasticsearch, lucene and others. 

## Key steps

* Define the index design. How to map data to the index?
* Write documentation how to setup and sync the indices
* Implement a search provider framework
* Implement providers for SQLAlchemy (fallback with limited functionality), elasticsearch and lucene
  These providers will hold the interface to query search engines for token, user and policy information


To have a quick search for any kind of data within privacyIDEA, indexing of this data and using a sophisticated would enhance the search speed a lot and at the same time reduces the amount of core code within privacyIDEA.

https://www.elastic.co/de/blog/how-to-keep-elasticsearch-synchronized-with-a-relational-database-using-logstash