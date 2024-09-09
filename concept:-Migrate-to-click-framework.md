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
- `token`: import tokens (this should probably be moved to the token-janitor)

#### Changes of the commands:
- `pi-manage admin add`: Option `-p` removed for passing a password, only
  `--password` is allowed now (if not given, the user will be prompted)
- `pi-manage admin change`: Option `-p/--password_prompt` changed to `--password`
- `pi-manage backup create`: Option `--conf_dir` changed to `--config_dir`
- `pi-manage backup create`: Option `--radius_directory` changed to `--radius_dir`
- `pi-manage realm` moved to `pi-manage config realm`
- `pi-manage resolver` moved to `pi-manage config resolver`
- `pi-manage policy` moved to `pi-manage config policy`
- `pi-manage policy p_export/p_import` removed
- `pi-manage event` moved to `pi-manage config event`
- `pi-manage event e_export/e_import` removed
- `pi-manage ca` moved to `pi-manage config ca`
- `pi-manage audit rotate_audit` renamed to `pi-manage audit rotate`
- `pi-manage authcache` moved to `pi-manage config authcache`
- `pi-manage hsm` moved to `pi-manage config hsm`
- `pi-manage config import` replaced by `pi-manage config importer` (with corresponding changes of parameters)
- `pi-manage config export` replaced by `pi-manage config exporter` (with corresponding changes of parameters)
- `pi-manage test` removed
- `pi-manage encrypt_enckey` moved to `pi-manage setup encrypt_enckey`
- `pi-manage setup encrypt_enckey` now has additional options `--outfile` and `--password`
- `pi-manage create_enckey` moved to `pi-manage setup create_enckey`
- `pi-manage create_pgp_keys` moved to `pi-manage setup create_pgp_keys`
- `pi-manage create_audit_keys` moved to `pi-manage setup create_audit_keys`
- `pi-manage createdb` removed (superseded by `pi-manage setup create_tables`)
- `pi-manage setup create_tables` now stamps the database by default. Use `-n/--no-stamp` to disable this
- `pi-manage dropdb` removed (superseded by `pi-manage setup drop_tables`)
- `pi-manage validate` removed
- `pi-manage profile` removed

All moved commands are still available from their original location but marked as deprecated and not visible with `-h/--help`.

### Not implemented:
- `test`: run the test suite. Useful only for developers, currently broken anyway
- `validate`: run an internal `/validate/check` request (was this used by anyone?)
- `profile`: run the debug server in profiling mode. Useful only for developers.

Since we now use the `entry_point` functionality, we could add some developer functionality to the `pi-manage` command in the root directory.

### TODO
- hide commands from main level and mark them as deprecated
- create a completion file
- update documentation to use the new structure
- remove logging info from default output but keep the information about the `pi.cfg` file which was used.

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
- tokeninfo (regexp)
- tokenattribute (regexp)
- tokeninfokey ?
- last_auth

### Ideas for new functions
- We can add 'and' and 'or' relations to the find option.
> This should be easy to achieve if we just have to fix an order for the and's and or's. In the current state, all find options are connected with and. If we say the form of the find part should be (a1 and a2 and a3...) or (b1 and b2...)... we can run _get_tokenlist with for with the ones of the a's and ones for the b's and then combine the lists.
> If we don't fix an order. The user must use braces for clarity
- tokenowner filter. (So we get only tokens assigned to a specific user)
- We can integrate the get_unused_tokens script to the token janitor.

### Examples
```
pi-token-janitor find --tokeninfo "! <name1>" --tokeninfo "<name2> == <value2>"
```

## privacyidea-usercache-cleanup
## privacyidea-cron