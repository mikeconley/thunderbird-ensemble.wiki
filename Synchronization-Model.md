Contact synchronization between Ensemble and external contact providers is a key goal of the project.

It's also pretty tricky. There are lots of edge cases to consider, and lots of places where things can go wrong.

Up until now, I've had a vague notion of how all of this is supposed to work. It's high time I wrote some of that stuff down, so people can poke holes in it, and help me make it better.

So, where should I begin?

## Vocabulary

### Contact Provider

A Contact Provider is some outside entity that can allow Thunderbird to access information about some contacts.

Examples:  the System Address Book, Google Contacts, Facebook, a Zimbra instance, or other CardDAV server.

### Contact Record

We're going to be tossing the word "contact" around a lot, and I want to distinguish the contacts that Thunderbird stores and knows about locally, and the contacts that are stored within Contact Providers. When I say "Contact Record", or "record", I'm talking about data stored in the Contact Provider.

Example: There might be a record for "Mike Conley" in the System Address Book.

### Connector

A mechanism for Thunderbird to communicate with a Contact Provider. These can be built-in, or registered via add-ons.

Example: CardDAV connector, LDAP connector, System Address Book connector, Facebook connector, etc.

## What level of sync are we talking about here?

I'm making the following assumptions:
* I think it's safe to say that if somebody is interested in syncing, that means they have contacts spread out over one or more contact providers.
* Those different places might represent contacts, and collections of contacts differently from one another.
* Thunderbird will do its best to make sure that when a user saves a contact with Ensemble, the fields in that contact will be written to the corresponding records for each contact provider.
    * It is the responsibility of the connector to make sure the fields that Ensemble sends "make sense" for the contact provider. *Dropping a field that a contact provider cannot contain is preferable over trying to shoe-horn it in with hacks.*
* Ensemble is not going to transparently try to equalize all contact records across each contact provider. Ensemble will support having records exist in one contact provider, without needing corresponding records to exist in all of the other contact providers.

[[/images/irregular-collections.png]]

## When does sync need to happen?

## Walk me through a sync