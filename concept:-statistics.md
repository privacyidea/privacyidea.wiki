"When was the last successful login for a token" can be seen from the audit log. We do not need stats for this single event.

More interesting questions are:
* list tokens/users
  * how often did they authenticate in the last month
    * successfully
    * failed
    then we could create a high score of the most authenticated tokens and the least authenticated tokens.
    -> There might be tokens, that are not used for a while anymore. Find these tokens and delete them.
  * most often used/failed tokens

* PIN reset, Token sync. What are the most often *helpdesk tasks* and who or which group (realm/resolver)
  causes them. In a more complex setup, this can be used to identitify costs for the help desk or identity
  where users need additional trainings.

* development over time. Are there users or tokens, where the failed authentication rises with the time?

* administrative actions.
  * Who is the most active admin.
  * Indicate which actions are used by admins, which actions are never used. This information can be used to
    strip down the admin rights or to ring alarm bells if some actions occur to often...

Each *statistic use case* should have a real "use" which could also result in consequences or actions to be taken.
There should be a way to define such *statistic use cases*. May also by using a github repository.

## Technical Thoughts

[[ pandas ]]

[[ stats-api ]]