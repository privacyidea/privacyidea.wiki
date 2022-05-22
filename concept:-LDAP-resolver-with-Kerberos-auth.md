In [#770](../issues/770) we are discussing authentication of users via Kerberos.
There are actually two different processes:
1. The Service Account which is required to query the AD needs to be authenticated (LDAP Bind)
2. We need to check the users password somehow in case the `otppin=userstore` policy is set (and for login at the WebUI)

