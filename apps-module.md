Apps Modules can be things like SSH, Local or LUKS.

These must be modules that can easily be written anew, since we can not anticipate all local/offline applications.

First some concrete thoughts so that we create an abstraction layer.

OTP PIN
--------
ouch! We can not retrieve the OTP PIN, since it is usually hashed.
We could however only retrieve the OTP PIN, if it is encrypted in the token database.
The retrieving client then know, if no OTP PIN is returned, it can not be used.

SSH app module
==============
For tokens like *password* and *spass* the Password (or nothing in case of *spass*) needs to be returned.
We also should return the **usernames** of the token owners, so that the client can adapt the passwords of the corresponding users.

Hm, the model should not only allow to assign a token to a client-app but either to assign a user to the client-app. In case of SSH then all tokens of the user, that are able to work with SSH would be passed to the client. The user/tokenowner would be located/matched on the client. Thus we do not need to add a username to the options.

**Possibility 2**: We only retrieve the token serial and the mapping to the local users is done by the client.

For token type *HMAC* or *TOTP* --- hm --- should we really return the HMAC seed???

For the new token type SSHKEY we retrieve the public key, which will be put into the authorized_keys of
the corresponding user.


local app module
=================
I think in fact it is the same as for SSH plus:

For tokentype *Yubikey/CR* we can return everything, that is needed for pam_yubikey (in fact the key?) to do local (offline) authentication.
(Yubikey/CR will not work with SSH, as the Yubikey needs to be plugged in where pam_yubikey is running - which in fact is the ssh server...)

LUKS app module
================
We do not need to worry about users here.

But: We need to determine the LUKS key slots. These should be stored in the additional options table.

The following data will be retrieved:
* **key slot**
* **password** for token type password
* **Challenge** and **Response** for token type Yubikey/CR in conjunction with https://github.com/cornelinux/yubikey-luks







