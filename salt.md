Salt can be used to distribute information to clients/other servers.

http://docs.saltstack.com/en/latest/ref/modules/index.html

Write a new key to the client machine:

`salt 'salt-minion' ssh.set_auth_key user='cornelius' key='AAAA....Q==' enc='ssh-rsa' comment="New Key"`

The key can also be pushed from a file:

`salt 'salt-minion' ssh.set_auth_key user='cornelius' source=<file>`

## Integration with privacyIDEA?

If privacyIDEA was installed on the same machine like salt, it could fill up the directory with the public SSH keys. salt would take care of distributing the keys.

Salt provides an API (http://docs.saltstack.com/en/latest/ref/clients/), which could make life easy to pass SSH keys to salt, to be distributed to the clients.