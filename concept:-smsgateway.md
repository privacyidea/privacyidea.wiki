Up to version 2.12 the configuration of the SMS Gateways is really awkard!

This configuration honestly sucks. 
http://privacyidea.readthedocs.io/en/v2.12/configuration/tokenconfig/sms.html#example

The administrator should not enter a dictionary!

Each SMS Gateway module should state, which configuration parameter it needs.

There are certain config parameters, that are needed for each SMS provider like...
...no, there are not. This could only be the timeout. But even this would not be necessary.

# SMS Provider API

An SMS provider needs a method to return

* the list of available keys
* allowed values for the keys (see HTTP_METHOD = [POST|GET])
* indicate if a key is required
* if individual parameters are allowed. 

Then the UI can be constructed based on these values.

## HTTP Provider

Keys:

* URL (required)
* HTTP_Method (GET/POST)  (required)
* RETURN_SUCCESS
* RETURN_FAIL
* PROXY
* TIMEOUT

Then there are additional parameters, which are different for any HTTP gateway. 
Instead of using SMS_TEXT_KEY, SMS_PHONENUMBER_KEY and we should use tags to be used in parameters like:

* &lt;otp>
* &lt;phone>
* &lt;user>

A SMS Gateway definition fills the above keys and a list of parameters with its either static values or the tags.

## Sipgate

Keys:

* USERNAME (required)
* PASSWORD (required)

No parameters.

## SMTP

Keys:

* MAILTO (required)
* SMTPIDENTIFIER (required, list of identifiers)
* SUBJECT
* BODY

No Parameters.

You can use the tags &lt;phone>, &lt;otp> and &lt;user>.