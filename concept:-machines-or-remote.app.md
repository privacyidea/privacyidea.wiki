Concept machines and remote apps
================================

This is related to issue #10

It should be possible to not only support yubikeys for an LUKS machine, but any Tokentype
for any kind of Remote.App on a client machine.

This can be:
 * yubikeys with LUKS
 * password with LUKS
 * yubikey (Challenge Response) with SSH
 * password with SSH
 * ssh key (new tokentype ;-) with SSH
 * HMAC with SSH
 * Yubikey (Challenge Resonse) with Login
 * Password with Login
 ...

So we need to store information like:
 * tokenserial or tokenid
 * machine name, machine_ip or fingerprint
 * remote.app-type
 * additional options depending on the remote.app-type like slot-number or username.

Idea
====

Thus we could provide some kind of key management system like an SSH key management system.

The remote.apps would be modules, that know how to handle the authentication items and provide them
to the client. This behaviour of the remote.app-modules would dependent on the token type.
The Yubikey-challenge-response auth item to be used with a SSH-app would have to be provided in a different way than an SSH key authentication item.

This would also require to provide additional agents on client side. Such an agent could 
request the necessary information from the privacyIDEA server like "give me the authorized keys for all users you know" and "give a challenge and a response of the Yubikey to fill the LUKS setup".

*The response should be digitally signed.*

Database structure
------------------

[[concept/remote.app: database structure]]

API for machines and tokens
---------------------------

[[concept/remote.app: API]]

Provide authentication items to the client
-------------------------------------------
The system knows **client machines** and which **tokens** are valid on this client machine and which **application** can be used with this token on the client machine.

Now the **client** must be able to fetch the information, that belongs to him.

The way the information is deliver for a certain app to the client is defined by an [[apps module]].

**TODO**: Somehow the server should identify the client.

This is a very first draft:

`/machine/gettokenapps?machine=<name>`

...will return the list of the tokens with its apps and the correponding authentication items for the apps.

At the command line:

`./privacyideaadm -U http://localhost:5001 --admin=admin2@admin -C machine_getauth --name=m4`

The type and contents of the authentication items are determined by the [[apps module]] and the token type.