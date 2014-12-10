The migration comes with the chance to rethink the policies.

There are different types of policies, which can be handled and implemented differently.
So, we need to group the existing policies.

Some examples:

   admin/enable, admin/disable, selfservice/delete, selfserivce/auth=, authenticate/otppin=, enrollment/ignore_autoassignment_pin

There are policies, that look more like configuration policies and some policies look like access or role policies.

### Configuration Policies

These policies define the behaviour of the system. Like: How should the user authenticate at the login page (selfservice/auth=). Or what password should be used, when the user authenticates (authenticate/otppin=).
How should autoenrollment be handled? (enrollment/ignore_autoassignment_pin).
These are 'settings' that could as well be defined in the system config like the "PrependPin".
The system configs could as well be moved to those configuration policies.

### Access or Role Policies

These are policies that define, if a user or group of user, is allowed to do something like
admin/enable, admin/disable, selfservice/delete, system/write, audit/view.

Usually this are boolean policies. But not all boolean policies are access policies.

Maybe the access or role policies could be implemented as decorators, to keep the functions themselves clean.


Do we need roles? Isn't a admin-policy something like a role, where users are assigned to such a policy?
What else policies are there?