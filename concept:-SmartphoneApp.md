For comments please use the issue https://github.com/privacyidea/privacyidea/issues/627

# Overall Requirements of the privacyIDEA Smartphone App

* The Smartphone App should be compatible to HOTP/TOTP.
* The App should provide an easy enrollment process, which
  should be secure.
* The App should be usable also if the smartphone has no
  internet connection.
* The App should be customizable for partners or customers.

## Compatible to HOTP/TOTP

The initial version of the App should simply display OTP values
according to HOTP or TOTP.

The App should be capable of running several profiles.

Later versions could support:

* OCRA
* Some kind of push/click Authentication

## Enrollment process

The enrollment process can be similar to this of the Google Authenticator App.
We can use an intent which either can be clicked on the smartphone or
transported in a QR-Code.

But the QR-Code should contain some more information.

1. The QR-Code MUST not contain the plain secret key to avoid
   copying the token.
   See: https://netknights.it/en/the-problem-with-the-google-authenticator/

2. The QR-Code contains only a *part* of the OTP secret.

3. The QR-Code can contain the information for *customization* like:
   * Look and Feel
   * Is the *part* of the OTP secret encrypted? Then the user would have
     to get the password via another channel.
   * Does the token need to be PIN protected?
   * Should this be the only token in the App?
   * Where does the *nonce* need to be sent via web request (http-destination)

If the user needs to, he will enter a password to *decrypt* the *part* of the secret.
He will enter a password to protect the secret.

The App will create a *nonce* and either send it via HTTP or the user will enter the *nonce*
in an enrollment page.

The App and the backend will create the OTP secret from

* the *part* of the secret and
* the *nonce*.

## Offline Capable

The enrollment process and also authentication should be able to perform offline.

In this case a *nonce* is displayed to the user during the enrollment process, which the 
user needs to enter in the enrollment dialog.

## Customizable

* The App should have a configurable look and feel.
* It should be able restrict the number of profiles/tokens e.g. to only one.
* Use Password to protect App or not.
* [ ] Allow HOTP
* [ ] Allow TOTP
* [ ] Enrollment process offline

This way the app could be configured to password protect a 
single TOTP-only token.

# Specification

**TODO** Some more details... here...
