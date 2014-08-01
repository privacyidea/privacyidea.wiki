Database structure
==================

We should use an extra **client machine table**. Thus we can provide additional information,
*description*, some kind of fingerprint, validity or *day of decommission*...

There is an n:m mapping for tokens to machines. And even a certain token can be mapped to one machine
several times for different *remote.app-types*.

Thus a **token machine mapping table** should contain the *id to the token* and to the *machine* but also 
the *remote.app-type*. If this is an identifier a string or a reference to another table needs to be 
determined. 

In certain cases you do not want to assign tokens to machines/apps, but users. Take SSH. In this case you would want to assign the user to a machine and allow all tokens of the user to be used.
The user in privacyIDEA
consists of the userid, the resolver and the realm. The linking user-machine-app should only be done once,
so if the user receives new token, he can authenticate with this token (login to SSH) without the 
machine-app-mapping needed to be renewed.

Finally the the mapping table needs to have additional options (1:n). An **option table** might contain *key* *values* with a foreign key to the *token machine mapping table*.

Tables:

* Machine (the actual client machine)
* MachineToken (to assign tokens to machines + apps, like LUKS)
* MachineUser (to assign users to machines + apps, like SSH)
* MachineTokenOptions 
* MachineUserOptions 

[[Next|concept remote.app: API]]
