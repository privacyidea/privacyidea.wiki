This is ment to work out the issue #24.

### Cert Rollout API

#### Module

There should be a base class for modules to enroll soft-certificates to the users browser.
Each **module** may define:

* what is contained in the certificate
* How the certificate is obtained, e.g.
  * issued from a CA
  * fetched from a Web API
  * imported from a file...

So this **CA connector base class** needs the following methods:

* request cert
  * create key server side
  * create key on client side
  * via PKCS10
* pending certificates
  * CA Manager approval
  * the token/init of would not create a certificate but a pending certificate request, that needs to be approved by a CA manager. So we need some kind of approve method.
* get_templates
  * Does the CA provide some kind of certificate templates
* publish cert
  * The certificate might get published somewhere
* publish CRL


#### instance

You can define **instances** from those modules / CA Connector types.

see [[concept: certificates/module-api]]

#### Policies

**Policies** must be defined, that define:
* how many certificates a user may possess
* from which instance a user is allowed to get certificates
* if an administrator interaction is required (like an RA)
* If the user needs to enter additional input information
Policies will be different for different modules. 

### TokenType
The tokentype should be "certificate".
The tokeninformation needs to contain additional attributes to tell, which module-instance is used with this certificate. A certificate can be imported to or created by privacyIDEA (via the CA connector). 

This information should be stored in the tokeninfo database field.
The certificate itself needs to be stored somewhere else. Eventually we need to enhance the database model?
The otpkey should only contain the private key, if the private key is stored on the server!

see [[concept: certificates/database]]

One Day we might support smartcards. A smartcard could contain several certificates, so what would be the relations between certificates and a smartcard?
Or will there be a `tokentype=smartcard` and will there be relations between different tokentokens, i.e. a token might contain other tokens. (like a smartcard may contain other certificates)

Enroll A Certificate Token: [[concept: certificates/enroll]]

### Authentication

see [[concept: certificates:/authentication]]

Authentication is usually performed against the application.
But maybe it could also be performed against privacyIDEA by adding an additional controller

   /validate/certcheck

which is only accessible with the correct client certificate.
In apache we could setup an on-directory-verification:

<pre>
    SSLCACertificatePath
    &lt;location /validate/certcheck&gt;
    SSLVerifyClient require
    &lt;location&gt;
</pre>

(see https://httpd.apache.org/docs/2.2/mod/mod_ssl.html#sslverifyclient)

The `SSLCACertificatePath` would contain all CAs managed by privacyIDEA.

The user then could find a credential behind this link, that he could only use, when he had a client cert. Then he could use this credential to authenticate to an non-client-certificate-aware application using this credential, which would be checked against privacyIDEA. (Many API calls)



### Thoughts
Should a certificate module implement the CMP Certificate Management Protocol?
http://tools.ietf.org/html/rfc4210
https://en.wikipedia.org/wiki/Certificate_Management_Protocol

Javascript CertEnroll/[html keygen](http://www.w3schools.com/tags/tag_keygen.asp) (https://stackoverflow.com/questions/9197484/generating-client-side-certificates-in-browser-and-signing-on-server/9198400#9198400)

https://help.ubuntu.com/community/GnuTLS
https://pypi.python.org/pypi/python-gnutls/