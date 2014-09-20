This is ment to work out the issue #24.

There should be base class for modules to enroll soft-certificates to the users browser.
Each **module** may define:

* what is contained in the certificate
* How the certificate is obtained, e.g.
  * issued from a CA
  * fetched from a Web API
  * imported from a file...

You can define **instances** from those modules.

**Policies** must be defined, that define:
* how many certificates a user may posses
* from which instance a user is allowed to get certificates
* if an administrator interaction is required (like an RA)
* If the user needs to enter additional input information
Policies will be different for different modules. 