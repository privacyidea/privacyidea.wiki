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

## Examples

### format string
Python 2:
* as long as we stay in ascii, everything is fine<br/>
`'{}'.format('Hallo')` => `'Hallo'`
* but:<br/>
`'{}'.format(u'Hallö')` => `UnicodeEncodeError`<br/>
`'{}'.format('Hallö')` => `'Hall\xc3\xb6'`<br/>
`u'{}'.format('Hallö')` => `UnicodeDecodeError`<br/>
`u'{}'.format(u'Hallö')` => `u'Hall\xf6'`<br/>

Python 3:
* `b'{}'.format(b'Hallo')` => `AttributeError: 'bytes' object has no attribute 'format'`<br/>
`'{}'.format(u'Hallö')` => `'Hallö'`
* but:<br/>
`'{}'.format(b'Hallo')` => `"b'Hallo'"`
