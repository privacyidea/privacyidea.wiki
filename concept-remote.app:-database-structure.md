Database structure
==================
The Machines
------------
Just like the UserIdResolvers the machines should not be defined in privacyIDEA.
THere are other source, where machines are already contained. This can be LDAP directories like the active directory or some managing tools like puppet, chef or salt.

So we define *MachineResolvers* to access *MachineStores*.

=> Table **MachineResolver** and **MachineResolverConfig**

MachineResolver:
* id
* name
* type
* isactive

MachineResolverConfig:
* id
* machine_id (ForeignKey)
* Key
* Value
* Type
* Description

This way we can address all possible MachineStores.

The first MachineResolverType to implement would be the Active Directory Resolver to fetch Machine definitions from Active Directory, SAMBA4 or Univention Corporate Server.
(see Issue #96)

> At the moment it is not planned to have a concept for grouping several MachineResolvers. So the system will know all machines found by all active resolvers.

Relation tables
---------------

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

* MachineResolvers (the machines)
* MachineToken (to assign tokens to machines + apps, like LUKS)
* MachineUser (to assign users to machines + apps, like SSH)
* MachineTokenOptions 
* MachineUserOptions 

[[Next|concept remote.app: API]]
