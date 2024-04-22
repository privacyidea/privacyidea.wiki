Migrate scripts and tools to click (https://github.com/privacyidea/privacyidea/issues/2498)

# Scripts
## pi-manage
### Structure
`pi-manage` now uses several sub-commands to clean up the main command level:
- `admin`
- `api`
- `audit`
- `backup`
- `config`: Runtime configuration: `authcache`, `ca`, `event`, `export`, `hsm`, `import`, `policy`, `realm`, `resolver`
- `db`: Alembic migration
- `routes`: Flasks  list of available routes (new)
- `run`: Flasks `runserver` command
- `setup`: Setup privacyIDEA: `create_audit_keys`, `create_enckey`, `create_pgp_keys`, `create_tables`, `drop_tables`, `encrypt_enckey`
- `shell`: Flasks shell
All commands are still available from the main level (and still visible with `-h`).

Not implemented (yet):
- `token`
- `test`
- `validate`
- `profile`

### TODO
- hide commands from main level and mark them as deprecated
- create a completion file
- update documentation to use the new structure
- remove logging info from default output

## privacyidea-get-serial
## privacyidea-get-unused-tokens
## privacyidea-standalone
## privacyidea-token-janitor
### fetchers of the token janitor
parameter | description | changes 
-- | -- | --
set-tokeninfo-key | set a new tokeninfo-key | with the new version we can set more than one (like --set-tokeninfo-key tokeninfo_key1: tokeninfo_value1, tokeninfo_key2: tokeninfo_value2) and we can delete values (like: --set-tokeninfo-key tokenifo_key: ) 
tokeninfo-value-before | Interpret tokeninfo values as datetimes, match only if they occur before the given ISO 8601 datetime | will no longer be used in stat we use regexp for this like: --tokeninfo-value tokeninfo<1.1.1970
tokeninfo-value-after | Interpret tokeninfo values as datetimes, match only if they occur after the given ISO 8601 datetime | will no longer be used in stat we use regexp for this like: --tokeninfo-value tokeninfo>1.1.1970
tokeninfo-value-greater-than | Interpret tokeninfo values as integers and match only if they are greater than the given integer | will no longer be used in stat we use regexp for this like: --tokeninfo-value tokeninfo>100
tokeninfo-value-less-than | Interpret tokeninfo values as integers and match only if they are smaller than the given integer | will no longer be used in stat we use regexp for this like: --tokeninfo-value tokeninfo<100
tokeninfo-value | The tokeninfo value to match | 
has-not-tokeninfo-key | filters for tokens that have not given the specified tokeninfo-key |
has-tokeninfo-key | filters for tokens that have given the specified tokeninfo-key | 
tokeninfo-key | The tokeninfo key to match | 
tokenattribute-value-greater-than | Match if the value of the token attribute is greater than the given value | will no longer be used in stat we use regexp for this like: --tokenattribute-value tokenattribute>100
tokenattribute-value-less-than | Match if the value of the token attribute is less than the given value | will no longer be used in stat we use regexp for this like: --tokenattribute-value tokenattribute<100
tokenattribute-value | The value of the token attribute which should match | 
tokenattribute | Match for a certain token attribute from the database rollout_state failcount can be used with **tokenattribute-value, tokenattribute-value-less-than** or **tokenattribute-value-greater-than** | 
tokentype | The tokentype to search | 
serial | A regular expression on the serial | 
description | A regular expression on the description | 
attributes | Extends the "listuser" function to display additional user attributes | 
tokenrealms | A comma-separated list of realms, to which the tokens should be assigned | 
sum | In the case of the action "listuser", this switch specifies if the output should only contain the number of tokens owned by the user | 
action | allowed actions: **mark, disable, delete, export, listuser, sum, tokenrealms** | 
csv | In the case of a simple find, the output is written as CSV instead of the formatted output. | 
yaml | In the case of a simple find, the output is written as YAML instead of the formatted output. | 
last_auth | Can be something like 10h, 7d, or 2y | 
assigned | True\|False\|None | 
active | True\|False\|None | 
orphaned | Whether the token is an orphaned token. Set to 1 | 
b32 | In case of exporting found tokens to CSV the seed is written base32 encoded instead of hex. | 
chunksize | Read tokens from the database in smaller chunks to perform operations.| 


### Structure
```
pi-token-janitor [--chunksize] find|loadtoken|updatetoken [match parameter] action [action parameter]
```
Actions:
- list (default)
- export
- edit
  - disable
  - delete
  - unassign
  - mark?
  - tokenrealms
    - positional: realm
    - options: exists?
  - description
    - positional: "description"
  - tokeninfo
    - positional: key1:value 1, key2:value2

Match options:
- orphaned (bool)
- active (bool)
- assigned (bool)
- tokentype (str)
- description (regexp)
- serial (regexp)
- tokeninfo...
- tokenattribute...

### Examples
```
pi-token-janitor find --tokeninfo "! <name1>" --tokeninfo "<name2> == <value2>"
```

## privacyidea-usercache-cleanup
## privacyidea-cron