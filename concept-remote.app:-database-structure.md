Database structure
==================

We should use an extra **client machine table**. Thus we can provide additional information,
*description*, some kind of fingerprint, validity or *day of decommission*...

There is an n:m mapping for tokens to machines. And even a certain token can be mapped to one machine
several times for different *remote.app-types*.
Thus a **token machine mapping table** should contain the *id to the token* and to the *machine* but also 
the *remote.app-type*. If this is an identifier a string or a reference to another table needs to be 
determined..

Finally the the mapping table needs to have additional options (1:n). An **option table** might contain *key* *values* with a foreign key to the *token machine mapping table*.

Tables:

* ClientMachine
* MachineToken
* MachineOptions 

[[Next|concept remote.app: API]]