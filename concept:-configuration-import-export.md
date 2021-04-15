# Concept: configuration import/export

In issue [#2455](https://github.com/privacyidea/privacyidea/issues/2455) the concept of a more streamlined import/export of the privacyIDEA configuration is proposed.

With this page we want to track the conceptual work on that issue.

## Data to export
- general config
  - Basically a key-value(-type) store in the [database](https://github.com/privacyidea/privacyidea/blob/9da257537097843005ada5af56de2bc2861b1abb/privacyidea/models.py#L745)
  - The data is available as a dictionary in the [Config](https://github.com/privacyidea/privacyidea/blob/d8be91968598dc239fcc58266f1f1939f1045922/privacyidea/lib/config.py#L111) object
  - We might not need/want all the data exported/imported
  - Add export to [`LocalConfigClass`](https://github.com/privacyidea/privacyidea/blob/d8be91968598dc239fcc58266f1f1939f1045922/privacyidea/lib/config.py#L185) object
- token specific general config
  - Token specific settings like OTP Hashlib, default SMS/Email/RADIUS/Remote server, questions for Questionaire-Token, ...
  - They are in the general config but prefixed like `sms.identifier`, `question.question.1`, `totp.hashlib`, ...
- ca connectors
  - This requires some more work since a lot of the configuration resides on the file system
- events
  - Add export to the [`EventConfiguration`](https://github.com/privacyidea/privacyidea/blob/4426763512add00f8daa16877c28a2038e0c4d0f/privacyidea/lib/event.py#L253) object
  - The `EventConfiguration` object contains a list of events as dictionaries
- machine resolver
  - We could use the [`BaseMachineResolver`](https://github.com/privacyidea/privacyidea/blob/e7387bdde996a4bf376e83703d9fe8eb2544e915/privacyidea/lib/machines/base.py#L101) object to add an export functionality (which also checks the data for validity) but the import has to be done from the outside with [`save_resolver`](https://github.com/privacyidea/privacyidea/blob/f222f5f4315fbbac80bc5f7bdc806839180f85d3/privacyidea/lib/machineresolver.py#L51).

- periodic tasks
- policies
  - Add export to the [`PolicyClass`](https://github.com/privacyidea/privacyidea/blob/2bf8295da409b0f86483b11ae1fb3badd928650b/privacyidea/lib/policy.py#L443) object
  - The `PolicyClass` object contains a list of policies as dictionaries
- privacyidea servers
- radius servers
- realms
- resolver
  - We have no explicit resolver objects, just a dictionary attached to the config object.
- sms gateways
- smtp servers
- HSM

## pi-manage command structure

A possible command structure could be

~~~shell
    pi-manage config exporter list # list all registered config sections
    pi-manage config exporter expsth realm resolver event   # Add a list of sections
    pi-manage config exporter all # maybe to export all sections
    pi-manage config importer ...
~~~

The goal is to have only limited commands on the top level!

## Idea
Since the classes containing the above data are somewhat different the idea would be to introduce a Base-Class or Interface which provides the necessary (virtual) functions `import` and `export`.
