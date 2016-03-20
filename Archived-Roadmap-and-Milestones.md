**This is outdated information that has been left here in case future work might find it interesting or useful.**

This is a tentative roadmap and set of milestones for the Ensemble project.

This list is likely subject to change since I'm usually pretty bad at predicting the future.

## 0.1

This milestone's purpose is to show that it is possible to construct and test a contact storage service using Backbone.js.

**[Achieved September 23, 2012](https://github.com/mikeconley/thunderbird-ensemble/tree/0.1)**

* Basic Contact back-end infrastructure - mostly proof-of-concept.
* Ability to dump 500 fake contacts into the old address book
* Ability to import all contacts from old address book, and write them to the new contact store
* Ability to display the imported contacts

## 0.2

In 0.1, we showed that we can display 500 fake contacts. It wasn't pretty, but it proved our point.

Now, we need to make it prettier. We need to take the data and feedback we've collected from [the mock-up experiment](https://github.com/mikeconley/ensemble-ui-mock/), and implement the foundational bits of the design.

_Beyond importing via the debug tab, we're still read-only for now._

* Take eventual design from [Ensemble UI Mocking project](https://github.com/mikeconley/ensemble-ui-mock/), and implement the following parts:
    * The search input, with very basic searching on names and email addresses to start.
    * The contact list
    * The contact tag selector
    * The contact display pane (read-only)
    * Multi-contact display pane (read-only)
* Iterate on the external contact provider connector API with the community, and come up with a solid specification.
    * Convert the Thunderbird Mork Connector to implement this API.

## 0.3.1

We made things a bit prettier in 0.2. We've got something that people can poke at and play with, which is moderately cool. The next step is to implement external contact service integration.

**This is a really critical step. Sync is a major component of Ensemble, and we need to get this right.**

This is a lot of stuff to do, so I'm breaking this work up over two releases.

_We're still read-only for now._

* Implement tagging mechanism
    * Ensure that the mapping of external groups to tags works properly
* Implement CardDAV connector, and target / test with the following servers:
    * Google Contacts
    * Zimbra
    * SOGo
    * SabreDAV
    * *Davical*
    * *Radicale*
    * _More? Linagora's new CardDAV implementation for OBM?_
* Implement basic UI to manage instances of these connectors

## 0.3.2

Continuing the work from 0.3.1....

_We're still read-only for now._

* Implement System Address Book connector via ContactsAPI (conditional upon the WebAPI group getting ContactsAPI connected to the system address books...failing that, we might have to do it for them.)
* Implement LDAP connector
    * Likely using Mozilla's LDAP library via XPCOM.
    * We'll probably only support syncing with servers that support persistent search, so that we don't have to re-download the entire directory every time we want to sync.
* Refine and polish connector management UI

## 0.4

Now that we're talking with all of these external contact providers, we'd like to resolve any duplicates that they bring in.

_We're still read-only for now._

* Implement local de-duplicator
* Implement "conflict catcher"

## 0.5

It's time to start writing to the contacts database. This one is a biggie.

* Implement Awesome Field
* Implement targeted saving (can optionally save a contact to one or more connected services)
* Implement photo taker / selector
* Allow user to add and remove tags from single and multiple contacts
* Allow user to create a new contact
* Create contacts tag for the user's identities
    * Automatically create contacts for the user's identities

## 0.6

Now we need to modify Thunderbird to accept Ensemble, and its asynchronous goodness. This majority of the changes will likely be to add hooks for the add-on in core.

* Auto-completion in Composer
* Thread pane From and Recipient column
* Gloda!
* [Other stuff from this list, under the integration subheading.](https://github.com/mikeconley/thunderbird-ensemble/wiki/Big-Missing-Pieces)

## 0.7

* Fixups and polish
* Make search more powerful
* Testing release for wide audience!

## 0.8

* Fixups and polish
* Do any UI reiteration here.
* Testing release for wide audience!

## 0.9

* Fixups and polish
* Do any UI reiteration here.
* Testing release for wide audience!

## 1.0

* Major release!

## 1.1

* Begin preparation for merging in to core