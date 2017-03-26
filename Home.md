# Wiki

## Features

* Blacklist users - Comments by blacklisted users are automatically replaced by a placeholder text. The actual comments can be revealed with a click (when revealed, they cannot be hidden again).
* Whitelist users - Posts are highlighted.
* The toolbar button page has a button for disabling (and re-enabling) the script.
* The toolbar button page has link to the options page.
* The toolbar button page has statistics on how many comments where hidden and highlighted.
* The options page has lists of blacklisted and whitelisted users, and ability to remove them from either list. There is also an option to reset both lists.

In future version, copy the Labels feature from GitHub. In the options page, let users set up their own color-coded labels (e.g. spam, insult, etc), and make it easy to assign this label on a user when blacklisting them.

Develop single-user experience first. Then try to expand it to crowdsourced.

In a crowdsourced version, there is risk of abuse. For instance, if a sufficient number of trolls blacklist an innocent user, that person's may become invisible to other users of this extension. Being able to whitelist a user is one way of counteracting this, but whitelists can be abused too.

A user's blacklist/whitelist overrides the community opinion.

To blacklist a user, right-click the user name and select _Blacklist_ (a custom context menu option with a middle finger icon). To whitelist a user, select _Whitelist_ (with a thumb up icon). The icons used may be selected from a few options.
When blacklisting a user, that user's posts are instantly replaced by empty placeholders on the page (including the user name). When whitelisting a user, the user's posts are highlighted.

The template for blacklisted or whitelisted posts should be configurable.

There should also be an option to remove a blacklisting or whitelisting from a user.

Possible names:

* Lalala
* Noise reduction
* Blacklist
* Safe Space

## Multiple chances?
Consider having a threshold for blacklisting. The threshold would be an integer value stored along with the user name. A threshold value of 3 means users get 2 chances before they are actually filtered out. Comments from users with 1 and 2 marks should be marked somehow. There must also be a "blacklist immediately" option. All of this is probably version 2.0 functionality.

## Server storage

Another way of counteracting abuse of the service is to let every registration (i.e. blacklist or whitelist) be open and transparent, so that everyone can see who has blacklisted and whitelisted everyone else. This was, it's easier to spot fake users and trolls.

Each registration should result in the following fields being stored:

* target user (using a unique ID, such as channel url)
* source user (using the login, if possible)
* blacklist | whitelist
* reason (spam | insult | ... )
* timestamp for registration
* some kind of link to the comment that triggered the registration

## Multi-user features

There are a number of problems with a multi-user version:

* Risk of abuse
* Performance/scalability
* Amount of work

### Abuse

As the extension gains popularity​, it could become a tool for people to push an agenda, or to suppress dissidents. If the tool becomes sufficiently popular, some will use it to promote hate and propaganda. I can't think of a way to deal with this that will _not_ include human moderators.

### Performance/scalability

There is a performance cost in removing the posts of blacklisted users, and highlighting the posts of whitelisted users. The most performant way I can think of would be to collect the distinct data-ytid attributes on each loaded page, send them to a central server, and get them back with a number (-1 for blacklisted, 0 for neutral, 1 for whitelisted). I'm not sure how well this would scale when you get to millions of users in the blacklist/whitelist table. Also, I'm not sure if the server request would stall page loading, or if the page is first loaded with bozo comments which are then hidden.

### Amount of work

Building the multi-user features it a _much_ larger project that building a single-user version.
