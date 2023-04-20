# Concept for nested token types ([#1291](https://github.com/privacyidea/privacyidea/issues/1291))

## Why token-container?
In order to model the physical token representation correctly we need to be able to bundle token together in a container, e.g.
- A YubiKey contains several individual tokens (x509 certs, HOTP-Token, SSH-Key, ...)
- A mobile phone contains several token in an App (HOTP, TOTP, Push, ...)

Several objectives can be achieved by grouping token together:
- Mark all grouped token as "lost" if the YubiKey is lost.
- Require a PIN/FaceID for all token in the App

To be able to handle these containers we need to implement some kind of representation of the container.

## Ideas
- group tokens / token-types together
- physically connected tokens (One Yubikey contains x509 certs, HOTP-Token, SSH-Key)
- nested container: 

### Outlook
- PI should be able to set the PIN/PUK/Admin-PIN of a SmartCard (i.e. through the Yubikey enrollment client)
 
## Implementation ideas
- loosely coupled: each token can have a tag or container-id (like tokengroups)
  - easy to implement (just an additional column in the token table, maybe an additional tokencontainer table) 
  - all tokens still work individually like before
  - tokens in a container can still be assigned to different people

  - no container specific functionality (the tokencontainer table could include the container type)
  - no assignment of the container to a specific person

- token-container inherits from tokenclass
  - all token-specific functionality can be used with the container as well (must be implemented accordingly)
    - validate with one token in the container
    - validate with a specific token (type) in the container
    - mark all tokens in the container as lost
  - similar to the 4-eyes-token/remote-token
  - the container knows its tokens, no need to back-reference the individual token to the container (might com in handy anyway)
