A certificate would be enrolled via

   /token/init?type=certificate

Parameters are:

 * **request** The PEM encoded certificate request. This is used if the request was created earlier "offline".
 * **CA** Which CA is ment to sign the request
 * **user** the user to whom this certificate should be assigned
 * other parameters if the certificate should be created by this API call.

The Response can contain

 * either the signed certificate in PEM format (if it could be directly signed by the specified CA)
 * or the information about the pending request. In this case, something like a Pending Request ID
   should be returned. A CA manager needs to sign the certificate and when the certificate is signed 
   the user can fetch the certificate using the Pending Request ID.
