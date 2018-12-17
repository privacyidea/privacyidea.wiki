# Rollout Key URI

The creation of the push token is triggered by ``/token/init``.
The token enrollment of the push token is also a 2step enrollment.
In the first step, the privacyIDEA Server creates a QR code with a key uri like this:

    otpauth://pipush/PIPU0006EF85?url=https://privacyidea.org/enroll/this/token

## Tokentype

Basically we use the same schema like for the Google Authenticator and the privacyIDEA authenticator. The token type is  ``pipush`` (in contrast to ``hotp`` or ``totp``).

## Serial
The tokentype is followed by the serial number ``PIPU0006EF85``, that was created by the privacyIDEA server. 

## Parameter: Enrollment URL
The only parameter is the enrollment URL specified by ``url``.
This is the URL, that the push token will contact in the second enrollment step.


