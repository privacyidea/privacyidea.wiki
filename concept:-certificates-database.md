top: [[concept: certificates]]

The `tokentype=certificate` has additional information that need to be stored:

* used module-instance
* the certificate itself
* the private key

The validity period of the certificate can also be stored in the existing validity period fields in the **tokeninfo**.

The module-instance can be stored in the **tokeninfo**

The privacy key of the certificate can be stored in the **otpkey** field.

