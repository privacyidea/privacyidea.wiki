# Update Firebase Token 

This is not necessarily something that has directly to do with push poll, but: [firebase_tokens can change](https://firebase.google.com/docs/cloud-messaging/android/client#sample-register). A callback is triggered, if firebase changes the token of a device. So the app can listen to this callback and notify privacyIDEA that the firebase_token has been changed.

The app can call an endpoint per push token:

    POST /ttype/push HTTP/1.1
    Host: example.com

    new_fb_token=<new firebase token>
    serial=<tokenserial>
    timestamp=<timestamp>
    signature=SIGNATURE(<new firebase token>|<tokenserial>|<timestamp>)

It will sign the firebase_token, the serial and the timestamp to send this to the endpoint for updating the firebase_token in privacyIDEA.

A timestamp is included again. Otherwise a replay attack from last year could render a push token invalid.

### Response:
If the update is successful, the response is:
 
    HTTP/1.1 200 OK
    Content-Type: application/json

    {
      "jsonrpc": "2.0",
      "result": {
        "status": true,
        "value": true
      },
      "version": "privacyIDEA <version>",
      "id": 1,
      "time": <timestamp>,
      "signature": "rsa_sha256_pss:<response signature>"
    }

### Possible Errors:
- Timestamp not in ISO format: `{"status": false, "error": {"message": "ERR10: Could not parse timestamp <timestamp>. ISO-Format required."}}`
- Timestamp out of sync: `{"status": false, "error": {"message": "ERR10: Timestamp <timestamp> not in valid range."}}`

To avoid disclosing information all other errors will result in
- `{"status": false, "error": {"message": "ERR10: Could not verify signature!"}}`

The error code is always `HTTP/1.0 400 BAD REQUEST`
