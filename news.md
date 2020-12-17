This relates to [#1352](https://github.com/privacyidea/privacyidea/issues/1352) but can also relate to [#614](https://github.com/privacyidea/privacyidea/issues/614) and [#661](https://github.com/privacyidea/privacyidea/issues/661).

Administrators (or users) should be able to receive news about updates or bugs.
We also need an extra channel with news, that are only available to enterprise customers.

# Top level view

## Attributes

News can be presented in different channels like:

* Community
* Enterprise

They can have different attributes (see [#1352](https://github.com/privacyidea/privacyidea/issues/1352))

## Download

News should be downloaded or synced and stored locally, so that not every admin downloads all the news again.
A **policy** may decide, which admin or user is allowed to see which news.

The news would then be stored in a **database table** ``news`` with all the attributes.

The news could either be downloaded on each login (active action by an admin) or via a cron job.
Maybe a cronjob makes more sence, this way we can also update news, even if an administrator does not login for a while.
Then, event handlers could also make use of the news.

## Channels and Authentication

We should distinguish news for community (latest version) and news for admins (bug notifications, end of life) (see #2560).

Thus the privacyIDEA machine needs somehow to authenticate when fetching the news. An enterprise edition can have additional 
authentication means to authenticate. The privacyIDEA machine could send the subscription file (We could also switch from a subscripton
file to an x509 certificate for subscription and then this could be used to verify the request - webserver authentication).

* x509 certificate: Pro, we can use simple webserver folders. Con, we need to change from the subscription file to x509 certificates.
* Subscription file: Con, we need to implement our own application (complexity in the backend). Pro, no need to change anything in privacyIDEA.

## Display news

Depending on the **policies** news will be displayed to the user in the ``inform`` notifications.

I addition there should be an extra tab, with all the news.

## Who has seen what

If the user is supposed to see the news (depending on the policies) then he can read it and click it "away" (or we simply remember, that the news was displayed)

We need to remember this, so that this news does not get displayed to the user a second time.

The logic the other way round would be, to file new news in an ``inbox`` of each user, to whom it may concern. As we are currently do not know all the users, this seems a bit far fetched, so it might make more sense to track the read news.

News will be displayed to the user if
* it was not read yet,
* a corresponding policy exists
* the privacyIDEA installation has the matching version number
* the news is not expired (expiry date)

# Specification

## Database tables

### news

News are downloaded to this table.
pi.cfg contains a config entry list with the relevant download link.

The database columns are:

* id (sequence)
* uid
* pi_version_from (displayed to PI equal or greater than this version)
* pi_version_to (displayed to PI equal or smaller than this version)
* valid_from (Do not display before this date)
* valid_to (Do not display after this date)
* type (like updateinfo, news, invitation)
* severity (INFO, WARNING, DANGER)
* audience (admin, user)

### newstext

* id
* news_id (reference to news table)
* language (identfier of the languate "en", "de")
* text (the actual text as markdown)

I.e. a news object is downloaded and is available in two languages. It will create *ones* DB entry in ``news`` and *two* DB entries in ``newstext``.

The text in markdown could look like this:

<pre>
A new version 4.0 of privacyIDEA will be available on 2020-01-20. 
**Please be sure to run a backup before upgrading!**
</pre>

Or it could contain a link to a blog article, that describes the update process.

The markdown can be converted like this:

~~~~python
import markdown
html = markdown.markdown(news_text)
~~~~

The ``inform`` allows HTML like this:

~~~~javascript
inform.add("New privacyIDEA available. Read <a href='https://privacyidea.org' target=extern_news>more</a>.", {
  "html": true
});
~~~~

### newsread

This table contains the information, who has read the news:

* id
* news_id
* username (of the logged in user)
* realm (of the logged in user)

## The news files

The news files are yaml files, that look like this:

~~~~yaml
uid: unique-news-id
pi_version_from: 2.23
pi_version_to: 2.23.4
valid_from: 2018-12-31
valid_to: 2019-04-01
type: updateinfo
severity: INFO
audience: admin
text:
   de:
     Etwas ist faul im Staate Dänemark
     **und das ist ein fetter text*
     und das ist ein [link](https://privacyidea.org)
   en:
     When shall we three meet again?
~~~~

This can be simply loaded with ``yaml.safe_load(news)``.

## Policies

It is defined what a user will get displayed.
We can do **types** and **severities**.

* scope: webui
* action: news=&lt;TYPE>:&lt;SEVERITY> &lt;TYPE>:&lt;SEVERITY>

This way the policy framework will know, which news a logging in user is supposed to see, which severity level of which type.

## Program logic

### Fetching Code

We have a test file https://github.com/privacyidea/newsarchiv/tree/tests

1. fetch all the mentioned urls - this could be files in a diretory.
   These urls probably contains some yaml files.
   We could put one news in one file. 
   So we can also remove files, if they should not processed anymore

2. THe filenames are ``<news_uid>.yaml``, this way, the code can know, which news is already imported into the database.

### Displaying Code

The displaying code runs, when a user logs in. 

1. It checks which news would match according to the user, the policies, the news itself, which news are already read by the user. 
2. It then displays the news.
3. It then marks the news as read.

This is of course done via an API endpoint.

The inform.add has no timeount. This way the logging in user *has* to read it and actively remove it.