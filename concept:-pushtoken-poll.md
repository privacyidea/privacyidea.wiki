We often experience problems with push functionality.
So there could be a backup strategy for the push token to receive the challenge: Polling.

# Basic Idea

The push token needs to fetch (HTTP GET) the challenge data, privacyIDEA would usually send via firebase.
It is this data:
https://github.com/privacyidea/privacyidea/blob/master/privacyidea/lib/smsprovider/FirebaseProvider.py#L128

The token app can poll the data via

   GET https://privacyidea/ttype/push

This is the very same endpoint, that is sent to the app during the first [registration step](https://github.com/privacyidea/privacyidea/wiki/concept%3A-PushToken#parameter-enrollment-url)
This URL needs to be stored for **each** push token in the smartphone app.

.. note:: Each push token could have a different URL, since each push token could be enrolled on a different privacyIDEA server.

# Polling

## Request and Parameters

So the App will poll privacyIDEA to check, if challenges are available:

    GET https://privacyidea/ttype/push

    serial=<tokenserial>
    timestamp=<timestamp>
    signature=SIGNATURE(timestamp, tokenserial)

The signature with the private RSA token key is used to authenticate against privacyIDEA.
(signature could either be sent as parameter or as header)

The timestamp is used, to avoid replay attacks.

## Poll response