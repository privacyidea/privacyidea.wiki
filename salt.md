Salt can be used to distribute information to clients/other servers.

http://docs.saltstack.com/en/latest/ref/modules/index.html

Write a new key to the client machine:

    salt 'salt-minion' ssh.set_auth_key user='cornelius' key='AAAA....Q==' enc='ssh-rsa' comment="New Key"

The key can also be pushed from a file:

    salt 'salt-minion' ssh.set_auth_key user='cornelius' source=<file>

## Integration with privacyIDEA?

If privacyIDEA was installed on the same machine like salt, it could fill up the directory with the public SSH keys. salt would take care of distributing the keys.

Salt provides an API (http://docs.saltstack.com/en/latest/ref/clients/), which could make life easy to pass SSH keys to salt, to be distributed to the clients.

### get the keys on a client

If we are wondering, what ssh keys the user "cornelius" has on the client "salt-minion" we could run the following python code with a local salt-master:

    import salt.client
    local = salt.client.LocalClient()
    local.cmd('salt-minion', 'ssh.auth_keys', kwarg={ "user": "cornelius" }

If we would like to add a new key, we would do it like this:
(hm, which will only work, if the client is online! :-/ )

    import salt.client
    local = salt.client.LocalClient()
    local.cmd('salt-minion', 'ssh.set_auth_key', kwarg={"user": "cornelius", "config": "some description", "key": "aaa1234", "enc": "ssh-rsa"})

If we need to delete an old, existing key, we can do it like this:

    import salt.client
    local = salt.client.LocalClient(c_path='/etc/salt/master') 
    local.cmd('salt-minion', 'ssh.rm_auth_key', kwarg={"user": "cornelius", "key": "aaa1234"})

[[salt/setup user acl]]




