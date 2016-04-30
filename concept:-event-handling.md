# Event handling

We can define event handling rules.
An event handling rule consists of

* event (what happens during the HTTP Request)
  (type: dropdown/list)
* event dependent condition
  (type: probably string/free text)
* action (what needs to happen in case of the event)
  - notify via email
  - notify via SMS
  - block
  - trigger something...
* choose smtpserver config (action dependent)
* recipient/ list of recipients (action dependent)

## DB Model

* **id** (int)
* **ordering** - how should we do this? Maybe by storing the id of previous entry. 
  *this way we only have to change two entries when reordering one entry*
* **event** (varchar)
* **condition** (varchar)
  *I might not make much sense to allow an extra list of conditions, we would have to concatenate this list*
* **action** (varchar) 
  *The action would also specify some kind of module like "notification" which could contain notification
  via email or sms*
  Example: "notify"
* **subaction** (varchar)
  *This would be dependent on the above action module*
  Example: "via email"
* **parameter1**
  Example: "via smtpserver config"
* **parameter2**
  Example: "whom: user, admin..."

Paramter1 and Parameter2 could be lists, i.e. references to parameter tables. This needs to be clarified.
  
# Use Cases

## Notification

(see #360)

If an action a token is performed, the owner of the token can be notified.

## Autoenrollment / Token action

(see #391)

If some event happens (e.g. user **without token** successfully authenticates against the userstore via webgui), a token can be automatically enrolled.
If some certain event is happening, a token action like:

 * delete
 * block
 * reset
 * autoenroll

can be triggered.