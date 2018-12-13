# Unicode vs. byte-strings

this is the most difficult part since we want to keep Python 2 compatibility.
We have to explicitly state if we are using `byte` strings or `unicode` strings as much as possible.
Also this requires a lot of `encode()`/`decode()` calls throughout the code.

## Current approach

### crypto
- All crypto libraries use `bytes` as default unless stated otherwise
- All interfaces to crypto functions expect `bytes` unless stated otherwise

### models
- If the database column is of type unicode, the variable in the model should only contain unicode.
