This is related to issue #10.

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