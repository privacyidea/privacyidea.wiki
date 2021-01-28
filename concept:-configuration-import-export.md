# Concept: configuration import/export

In issue [#2455](https://github.com/privacyidea/privacyidea/issues/2455) the concept of a more streamlined import/export of the privacyIDEA configuration is proposed.

With this page we want to track the conceptual work on that issue.

## Data to export
- general config
- ca connectors
- events
- machine resolvers
- periodic tasks
- policies
- privacyidea servers
- radius servers
- realms
- resolvers
- sms gateways
- smtp servers

## Idea
Since the classes containing the above data are somewhat different the idea would be to introduce a Base-Class or Interface which provides the necessary (virtual) functions `import` and `export`.
