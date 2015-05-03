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



