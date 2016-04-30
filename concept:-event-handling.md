# Event handling

We can define event handling rules.
An event handling rule consists of

* **event** (what happens during the HTTP Request)
  (type: dropdown/list)
* event dependent **condition**
  (type: probably string/free text)
* **action** (what needs to happen in case of the event)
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
  *It might not make much sense to allow an extra list of conditions, we would have to concatenate this list*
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

Each *Event* is a certain location in the code. The *Condition* is the required state for the *action* to be called/performed.

## Autoenrollment for first use

* Event: User has logged in to UI
* Condition: User has no token
* Action: Autoenroll a token
* See: #391

## Monitor sensitive accounts

* Event: Authentication
* Condition: Authentication failed && user is in importand group/realm
* Action: notify administrator

## User monitors his tokens

* Event: Token event like Assign to user, reset/set PIN...
* Condition: This action was not performed by user but by administrator
* Action: notify user
* See: #360

User notification could be done via a configured service, like SMTP server or SMS (currently missing as service?), using avaiable information from userstore (email, mobile number).


