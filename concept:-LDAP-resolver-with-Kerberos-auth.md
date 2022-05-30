In [#770](../issues/770) we are discussing authentication of users via Kerberos.
There are actually two different processes:
1. The Service Account which is required to query the AD needs to be authenticated (LDAP Bind)
2. We need to check the users password somehow in case the `otppin=userstore` policy is set (and for login at the WebUI)

For both processes the machine needs to be joined to the AD (See https://www.redhat.com/sysadmin/linux-active-directory).
It is a good idea to adjust the `/etc/krb5.conf` and set the nameserver and timeserver to the AD as well.

For the first process we need the `gssapi` package and an authenticated user (`kinit`). This also works with a keytab file.
For an authenticated user (credentials in cache file: `klist`) we can use:
```python
from ldap3 import Server, Connection, Tls, SASL, KERBEROS
import ssl

tls = Tls(validate=ssl.CERT_NONE, version=ssl.PROTOCOL_TLSv1_2)
server = Server(HOSTNAME, use_ssl=True, tls=tls)
c = Connection(server, authentication=SASL, sasl_mechanism=KERBEROS)
c.bind()
print(c.extend.standard.who_am_i())
```

And with a keytab file:
```python
from ldap3 import Server, Connection, Tls, SASL, KERBEROS
import ssl

tls = Tls(validate=ssl.CERT_NONE, version=ssl.PROTOCOL_TLSv1_2)
server = Server(HOSTNAME, use_ssl=True, tls=tls)
c = Connection(server, user='<service>@<DOMAIN>', authentication=SASL, sasl_mechanism=KERBEROS,
               cred_store={'client_keytab': '/<path>/<to>/<keytab>'})
c.bind()
print(c.extend.standard.who_am_i())
```