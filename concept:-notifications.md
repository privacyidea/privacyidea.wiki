The user can be notified if anything happens to

  * his tokens
  * his account

Putting this into a policy we can also send the notification

  * for some realms/users and not for others
  * only if certain administrators perform actions (i.e. do not sent a notification if the superuser acts)

**scope**: notification

**actions**: mailconfig: -> select a central mail configuration

Notifications in case of Events
===============================

Token Management Events
-----------------------

see api/token.py

Authentication Events
---------------------

Send notification to the user, if an authentication was not successful.

**action**: auth_fail


CC of notifications
===================
Certain notifications might be interesting to system administrators like notification in case of failed logins.

**action**: cc=administrator@example.com

