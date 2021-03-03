This is derived from issue [#680](https://github.com/privacyidea/privacyidea/issues/680).

Although privacyIDEA reads users from existing user stores like LDAP or AD, in some cases it can be necessary to add additional information to the users. Some information might not be available in the user store or can not be managed in the used store.
The token admin e.g. wants to avoid, that a domain admin can change this user information, certain user settings, because it has a security relevance and the domain admin might not be entightled to do these security relevant settings in the user store.

# Top level requirements

Be able to add information to existing users within privacyIDEA.

# General questions

* should we call it user_option or user_attribute?
  The user is read from an external user source and already has attributes. So we are adding *additional attributes*, *internal attributes*,
  *additional options*. We need to avoid name clashing.

Call it **custom user attributes**.

# Implementation

## Database

Just like the ``tokeninfo`` is attached to a token, we could attach these additional user_attributes to users.
In contrast to a token (which has a database ID), we have no unique id for a user, but the user is identified by the tuple 
(user_id, resolver, realm_id).

**Question**: Should the user be identified only by (user_id, resolver) or by (user_id, resolver, realm_id). Should be be able to have different attributes if the user is located in different realms or should the user object in one user store have the same attributes in all realms. Well, for privacyIDEA the object from one user store can be different user objects in different realms. So I think we should have the attributes also attached to the realm.

Thus the database table contains the following columns:

* user_id (to identify the user object)
* resolver (to identify the user object)
* realm_id (to identify the user object)
* attribute_key
* attribute_value
* attribute_type

The attribute type could identify how the value is to be interpreted. -- like storing encrypted values / passwords.

## REST API

We need a REST API to *set* and *delete* user_attributes: 

* ``POST /user/attributes``, 
* ``DELETE /user/attributes``. 
* ``GET /user/attributes``. 

This is equivilent to the tokeninfo REST API.
While the attributes are also returned with a normal ``GET /user/<username>`` we probably should have an endpoint to explicitly get the internal/additional attributes.

The endpoint ``POST /token/info/<serial>/<key>`` is easier to handle since the token is uniquely identified by the one serial number.
The user is harder to identify. 

**Question**: Should we do this via parameters or via the URL like ``POST /user/attribute/<realm>/<resolver>/<uid>/<key>``?

### Overwriting originial attributes

The user_attributes should be returned when calling ``GET /user``. If we simply add the attributes to the user default return values, 
we can easily overwrite existing attributes from the user store. This would allow for new scenarios on the one hand.
On the other hand these attributes would be handled in the same way by all other components like the FreeRADIUS plugin.

**Question**: How are we supposed to support multi-value attributes?

## Using User attributes in polices

Just like the *tokeninfo* user_attributes should also be used in policies.
See https://github.com/privacyidea/privacyidea/blob/master/privacyidea/lib/policy.py#L756

.. Note:: Since we implement it that way, that additional attributes are returned within the userinfo ``User_obj.info``
   just overlapping the info from the resolver, we get this feature immediately free of charge.

## Policies to set or delete user attributes

The *additional user attributes* can be set and deleted by either an admin or a user.

In the scopes *admin* and *user* this could be:

* set_user_attributes
* delete_user_attributes

``set_user_attributes`` takes sth like a dict. We need to be a bit tricky here, since policy values does not allow comma.

    attr1: value1 value2 attr2: * *: 1 2

   which would be a dict like this:

    {
    "attr1": ["value1", "value2"],
    "attr2": ["*"],
    "*" : ["1", "2"]
    }

Meaning, it is allowed to set the attribute *attr1* either to the value *value1* or *value2*. The UI will provide a dropdown for this.
*This ensures, that the service desk user will not mis-type the value for a certain user attribute!*

The *attr2* could take any manual value.

All other attributes ("*"), would only have the allowed values of "1" or "2".

``delete_user_attributes`` would simply take a space separated list of attribute keys, that the admin (or user) is allowed to delete.

## WebUI

In the user view the additional attributes can be set. This could be a list, similar to the list of the tokens of a user.
If specific values are defined in the policy, then we will have a dropdown.

If the internal attributes are returned in the same way like the userstore attributes, then it is totally transparent for *displaying* the user details. 

We should have an attional button (if the admin or user is allowed to do so), which says, "Edit internal attributes". Then the admin/user
could get only the internal attributes (via ``GET /user/attributes/...``) and then edit them accordingly.

So UI needs to know, which attributes can be edited. Thus we need an additional endpoint, that is called to get the settable attributes.
This endpoint can be either called by the administrator for the current user in editing or for the user, who is editing his own data.
The endpoint could be ``GET /user/editable_attributes/`` which would return a list of attibutes, that can be edited. (what about deleting?)

~~~~json
{
   "set": {    
       "attr1": ["value1", "value2"],
       "attr2": ["*"],
       "*" : ["1", "2"]
       },
   "delete": ["*", "du", "da"]
}
~~~~

**SIDE EFFECT: The user information display is currently handled differently for administrator view and user view. The user can only change his 
password, not his attributes. The user handling is in a complete different controller 
(the userPasswordController). We would have to duplicate everything, so in a first step we only implement it
for administrators.**

### How to display things

The keys of the "set" entries:

* If the keys contain a "*" this would mean to allow a text entry field.
* other keys would mean to preset a drop down box to choose between "attr1" and "attr2".

If "attr1" is selected as key, then a drop down box for "value1" and "value2" has to be displayed.

If "attr2" is selected, a text field has to be displayed for the value.

This could be similar to the *options* in the HTTPSmSGatewayProvider.


  

## Event handler to set or delete user attributes

A new event handler modules allows to set, modify or delete user attributes.
This way, we can e.g. add attributes to a user, if he gets a token enrolled or has enrolled a token himself...

# Related topics

* Allow the usage of user_attributes in policies like in  [#1436](https://github.com/privacyidea/privacyidea/issues/1436)
* Use user_attributes for grouping users like in [#285](https://github.com/privacyidea/privacyidea/issues/285), for assigning tokens to machines.
* 