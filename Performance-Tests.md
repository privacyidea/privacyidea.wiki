The script at https://gist.github.com/fredreichbier/0d43824895e0fafc976d604d65c0edba can be used to create a lot of SPASS tokens. As it uses the lib layer for enrollment, it has to be run *on* the privacyIDEA instance:

```shell
python create-a-lot-of-tokens.py 10000 ucs https://privacyidea.local
```

will enroll 10000 SPASS tokens, assign them to users in the ``ucs`` realm and create two files, ``urls-success.txt`` and ``urls-fail.txt``. ``https://privacyidea.local`` is the URL under which the instance is reachable for other servers.

These files can be used with [siege](https://www.joedog.org/siege-home/) to create load on the privacyIDEA server. For that, copy the ``urls-success.txt`` and ``urls-fail.txt`` files to another server and run, e.g.:

```shell
siege -r10 -c4 -i -f urls-success.txt 
```

which will concurrently run 4 authentication requests 10 times, each time selecting a random URL from ``urls-success.txt``.