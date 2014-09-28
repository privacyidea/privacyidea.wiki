This is ment to work out the issue #24.

### Cert Rollout API

#### Module

There should be base class for modules to enroll soft-certificates to the users browser.
Each **module** may define:

* what is contained in the certificate
* How the certificate is obtained, e.g.
  * issued from a CA
  * fetched from a Web API
  * imported from a file...

#### instance

You can define **instances** from those modules.

#### Policies

**Policies** must be defined, that define:
* how many certificates a user may posses
* from which instance a user is allowed to get certificates
* if an administrator interaction is required (like an RA)
* If the user needs to enter additional input information
Policies will be different for different modules. 

### TokenType
Should the tokentype be "certificate"? SHould there be different tokentypes for different certificates
or should it be one toketype=certificate and be there additional attributes for the tokentype "certificate".

One Day we might support smartcards. A smartcard could contain several certificates, so what would be the relations between certificates and a smartcard?
Or will there be a tokentype=smartcard and will there be relations between different tokentokens, i.e. a token might contain other tokens. (like a smartcard may contain other certificates)

### Thoughts
Should a certificate module implement the CMP Certificate Manatement Protocol?
http://tools.ietf.org/html/rfc4210
https://en.wikipedia.org/wiki/Certificate_Management_Protocol

Javascript CertEnroll/[html keygen](http://www.w3schools.com/tags/tag_keygen.asp) (https://stackoverflow.com/questions/9197484/generating-client-side-certificates-in-browser-and-signing-on-server/9198400#9198400)

https://help.ubuntu.com/community/GnuTLS
https://pypi.python.org/pypi/python-gnutls/