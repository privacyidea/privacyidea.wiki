We often experience problems with push functionality.
So there could be a backup strategy for the push token to receive the challenge: Polling.

# Basic Idea

The app could fetch (HTTP GET) the challenge data privacyIDEA would usually send via firebase.
It is this data:
https://github.com/privacyidea/privacyidea/blob/master/privacyidea/lib/smsprovider/FirebaseProvider.py#L128

a.k.a. the smartphone_data in the pushtoken type:
https://github.com/privacyidea/privacyidea/blob/master/privacyidea/lib/tokens/pushtoken.py#L541 with signature.

The app can poll the data via

   GET https://privacyidea/ttype/push

This is the very same endpoint, that is sent to the app during the first [registration step](https://github.com/privacyidea/privacyidea/wiki/concept%3A-PushToken#parameter-enrollment-url)
This URL needs to be stored for **each** push token in the smartphone app, since each push token could be enrolled on a different privacyIDEA server.

# Polling

## Request and Parameters

The app will poll privacyIDEA to check if challenges are available:

    GET https://privacyidea/ttype/push

    serial=<tokenserial>
    timestamp=<timestamp>
    signature=SIGNATURE(timestamp, tokenserial)

The signature with the token private RSA key is used to authenticate against privacyIDEA.
(signature could either be sent as parameter or as header)

The timestamp is used to avoid replay attacks.

## Poll response

The polling response contains the challenge. Hey, in fact there could be more than one challenge, how should we handle this?

The challenge data would basically be the data from the FCM:
https://github.com/privacyidea/privacyidea/blob/master/privacyidea/lib/smsprovider/FirebaseProvider.py#L130
which is this signed data, the challenge string:

https://github.com/privacyidea/privacyidea/blob/master/privacyidea/lib/tokens/pushtoken.py#L549

(or a list of strings, if there is more than one challenge?)

The **nonce** in the string is unique for each authentication request. So the App needs to check, if the same challenge is delivered via Push notification and via Poll by checking the nonce. In this case, the app should only challenge/ask the user once.

## When to poll?

* At least one push token needs to be enrolled in the app
* Immediately when the App is opened / put into forground we can do the first poll
* Every 10s (or whichever number) we can poll
* When hitting a refresh button in the app / pulling downwards

# Update Firebase Token 

This is not necessarily something that has directly to do with push poll, but: firebase_tokens can change. A callback is triggered, if firebase changes the token of a device. So the app can listen to this callback and notify privacyIDEA that the firebase_token has been changed.

The app can call an endpoint per push token:

    POST https://privacyidea/ttype/push

    new_fb_token
    serial
    timestamp
    signature(new_fb_token, serial, timestamp)

It will sign the firebase_token and the serial to send this to the endpoint for updating the firebase_token in privacyIDEA.

A timestamp is included again. Otherwise a replay attack from last year could render a push token invalid.