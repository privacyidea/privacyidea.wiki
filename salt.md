Salt can be used to distribute information to clients/other servers.

http://docs.saltstack.com/en/latest/ref/modules/index.html

Write a new key to the client machine:

`salt 'salt-minion' ssh.set_auth_key user='cornelius' key='AAAA....Q==' enc='ssh-rsa' comment="New Key"`