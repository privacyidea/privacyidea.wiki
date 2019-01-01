This relates to [#1352](https://github.com/privacyidea/privacyidea/issues/1352) but can also relate to [#614](https://github.com/privacyidea/privacyidea/issues/614) and [#661](https://github.com/privacyidea/privacyidea/issues/661).

Administrators (or users) should be able to receive news about updates or bugs.

# Top level view

## Attributes

News can be presented in different channels like:

* Community
* Enterprise

The can have different attributes (see [#1352](https://github.com/privacyidea/privacyidea/issues/1352))

## Download

News should be downloaded or synced and stored locally, so that not every admin downloads all the news again.
A **policy** may decide, which admin or user is allowed to see which news.

The news would then be stored in a **database table** ``news`` with all the attributes.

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

## Policies

## Python Modules
