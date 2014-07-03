API
===

Create a machine
-----------------

`   /machine/create?name=machine1&ip=1.2.3.4&desc="Some machine"`

Will create a machine with a unique name.

Also privacyideaadm contains the command:

`./privacyideaadm -U http://localhost:5001 --admin=admin2@admin -C createmachine --name=Test1234 ip=12.12.12.12`

Delete a machine
-----------------

`   /machine/delete?name=machine1`

Delete the machine if it exist


Also privacyideaadm contains the command:

`./privacyideaadm -U http://localhost:5001 --admin=admin2@admin -C deletemachine --name=Test1234`


Show machines
--------------

`   /machine/show?name=machine1`

Either list all machines or only one

Also privacyideaadm contains the command:

`./privacyideaadm -U http://localhost:5001 --admin=admin2@admin -C showmachine`

Create a configuration between machine and token including all options
----------------------------------------------------------------------

`/machine/addtoken?machine=....&serial=...&apptype=....`

At the command line:

`./privacyideaadm -U http://localhost:5001 --admin=admin2@admin -C machine_addtoken --name=m4 --serial=OATH00013752 --app=SSH`

delete a config
---------------

`/machine/deltoken?machine=....&serial=...&apptype=....`

This is the unique tuple of (machine, serial, apptype)

If a token is deleted SQLA should not complain about the token_id foreign key. 
Rather is should delete this configuration, to.
The normal use case is to delete a token and not to care about, on which machines this token was allowed
to be used.

At the command line:

`./privacyideaadm -U http://localhost:5001 --admin=admin2@admin -C machine_deltoken --name=m4 --serial=OATH00013752 --app=SSH`


show  configs
-------------
A machine could use this API call to get the config this machine and a certain application like:
"give me the configuration for ME-machine and SSH".

This configuration would be digitally signed and the client could verify the genuineness of the provided configuration.

At the command line:

`./privacyideaadm -U http://localhost:5001 --admin=admin2@admin -C machine_showtoken`
