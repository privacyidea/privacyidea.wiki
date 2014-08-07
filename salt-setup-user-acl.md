As you do not want to run the salt command as root, set up like this for user privacyidea:

/etc/salt/master:

    client_acl:
        privacyidea:
            - ssh.*

Thus the user privacyidea is allowed to issue all ssh commands.

The user privacyidea needs to have read and write access to some things like:
/var/run/salt, /var/cache/salt...

You can find out by running

    salt -l debug 'salt-minion' ssh.auth_keys cornelius

and what the errors :-)