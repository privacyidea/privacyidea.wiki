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

    GET /ttype/push HTTP/1.1
    Host: example.com

    serial=<tokenserial>
    timestamp=<timestamp>
    signature=SIGNATURE(<tokenserial>|<timestamp>)

The timestamp should be a string conforming to ISO 8601. If no timezone offset is present, UTC is assumed by the server.

The signature is created from the string `"<tokenserial>|<timestamp>"` with the token private RSA key and is used to verify authenticity against privacyIDEA.

The timestamp is used to avoid replay attacks.

## Poll response

The polling response contains a list of challenges.

    HTTP/1.1 200 OK
    Content-Type: application/json

    {
      "jsonrpc": "2.0",
      "result": {
        "status": true,
        "value": [
          {
            "nonce": "TGFATZDC72XKLVZLYN2KJQHV5NG2HV7T",
            "question": "Do you want to confirm the login?",
            "serial": "PIPU00009D55",
            "title": "privacyIDEA",
            "sslverify": "1",
            "url": "http://test/ttype/push",
            "signature": "<data>"
          }
        ]
      },
      "version": "privacyIDEA 3.4.dev2",
      "versionnumber": "3.4.dev2",
      "id": 1,
      "time": 1597066914.4999092
    }

In case no challenge is available the `"value"` is just an empty list.

The **nonce** in the string is unique for each authentication request. So the App needs to check, if the same challenge is delivered via Push notification and via Poll by checking the nonce. In this case, the app should only challenge/ask the user once.

### Possible error results:
- Polling not allowed: `{"status": false, "error": {"message": "ERR303: Polling not allowed!"}}`
- Timestamp not in ISO format: `{"status": false, "error": {"message": "ERR10: Could not parse timestamp <timestamp>. ISO-Format required."}}`
- Timestamp out of sync: `{"status": false, "error": {"message": "ERR10: Timestamp <timestamp> not in valid range."}}`
- Serial does not exist: `{"status": false, "error": {"message": "ERR10: Could not verify signature!"}}`
- Signature failure: `{"status": false, "error": {"message": "ERR10: Could not verify signature!"}}`

The error code is always `HTTP/1.0 400 BAD REQUEST`

### Implementation detail:
If the timestamp corresponds to the allowed time interval, the only error is `"Could not verify signature!"` regardless of the actual error (token not found, signature wrong, token not properly configured, ...).
This is to avoid disclosing information about the push tokens in the system. However by comparing the time span of the request it could be possible to determine if i.e. a signature was verified or not.

## When to poll?

* At least one push token needs to be enrolled in the app
* Immediately when the App is opened / put into forground we can do the first poll
* Every 10s (or whichever number) we can poll
* When hitting a refresh button in the app / pulling downwards

# Update Firebase Token 

This is not necessarily something that has directly to do with push poll, but: firebase_tokens can change. A callback is triggered, if firebase changes the token of a device. So the app can listen to this callback and notify privacyIDEA that the firebase_token has been changed.

The app can call an endpoint per push token:

    POST /ttype/push HTTP/1.1
    Host: example.com

    new_fb_token=<new firebase token>
    serial=<tokenserial>
    timestamp=<timestamp>
    signature=SIGNATURE(<new firebase token>|<tokenserial>|<timestamp>)

It will sign the firebase_token, the serial and the timestamp to send this to the endpoint for updating the firebase_token in privacyIDEA.

A timestamp is included again. Otherwise a replay attack from last year could render a push token invalid.
