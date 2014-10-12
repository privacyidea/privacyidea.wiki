# Certificate Module API

The base class needs to provide the following methods, that the modules-instances need to define

## create_certificate

`create_certificate(user, keylength, validity_start, validity_stop, certtype, options)`

In this case the user ask the server to create a key pair and to create the certificate.
Depending on the module the certificate may be created, self signed, requested from a CA, read from a directory.
The user may request a keylenght and a validity period, but the module-instance could also define, that it
will only issue 2048bit certs or only certs for one year... and overrule the requests of the user.

The user should be identified by `userid`, `resolver` and `realm`.

Thus the created token of type `certificate` can be assigned to the correct user.

If the module-instance can issue different certificate types, the requested type can be specified by `certtype`.

## sign_request

`sign_request(user, request)`

The user has created a certificate request on his own and only sends the request to the module-instance to get it signed.

## get_certtypes

`get_certtypes()`

Ask the module-instance what certificate types it can provide.
This could return a dictionary with information about the certtypes and the allowed keylength and validity periods

<pre>
{"type1": {"keylen": "2048"},
          {"validity": "760"},
 "type2": {"keylen": "4096"},
          {"validity": "2000"},
}
</pre>