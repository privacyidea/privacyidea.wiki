# End to display encryption for two factor authentication
## Basic idea

[e2de](http://www.e2de.info/) will be handled by a usual tokentype, which is a challenge response token.

`tokentype = e2de`

A user, who is able to receive an encrypted image has e.g. a public private keypair.
The public key will be stored in the `otpkey` database field.

## Workflow and basic API

The user *alice* has a e2de token assigned. The e2de token has a token pin "secretpin".

The Application (like a Radius Credential Provider - where the user should authenticate) sends a "challenge" to privacyIDEA. This challenge contains the username and the OTP PIN. The normal authentication API is used:

`/validate/check?user=alice&pass=secretpin`

privacyIDEA validates that the passed `pass` is the OTP PIN of the e2de token, that the e2de token is a challenge response token and creates a "challenge".

E.g. this is done by creating an image. This image contains a keypad and a sentence like "please enter the number 128734 on the keypad". The number might be a random number. 
In the json response it also returns a transactionid.
Alternatively the user may memorized his own personal number and the digits on the keypad are in a random order.

The application records the clickevents and the coordinates of the clicks.
Then it serializes the coordinates and returns to privacyidea:

`validate/check?user=alice&pass=120.23,201.21,21.75,9.2,23.87,56.23&transactionid=29380502304783`

`pass` being the serialized coordinates of the clicks.

privaxyIDEA can now check with the image, if the clicks were located at the correct position.
If so, it returns the successful authentication as described at [api.privacyidea.org](http://api.privacyidea.org/privacyidea.controllers.validate.ValidateController-class.html#check)

