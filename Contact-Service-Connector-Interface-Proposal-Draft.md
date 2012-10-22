## No Plan Survives Battle

Designing an interface before you have consumers isn't easy, and I've almost certainly overlooked things or gotten a few things wrong. But I think it's better to go in with a small kernel of a plan.

Anyhow, this is my disclaimer that these interfaces might change over time. But it's a start.

## Promises

Asynchronous functions should return a [Promise](http://wiki.commonjs.org/wiki/Promises/A), using toolkit's [Promises library](http://mxr.mozilla.org/mozilla-central/source/toolkit/addon-sdk/promise/core.js).

## Connector Class

To be implemented in order to connect to contact providers. Some of this will be boilerplace that can likely be implemented in a base class for subclassing.

```
class {
  /**
   * Constructor
   * Called by the Connector Manager when its time to create a new instance of this class.
   * Unless you're testing, you probably shouldn't be instantiating one of these on your own -
   * you should let the Connector Manager take care of that.
   *
   * @param aAccountKey the unique accountKey assigned to this instance. Maps to the preferences
   *                    branch being used to store preferences.
   * @param aRecordChangesCbObj the callback object that should be called when changes are coming in from
   *                            the contact provider. Defined in more detail in the next section. Can be
   *                            null if isSyncable is false.
   */
  (constructor): function(aAccountKey, aRecordChangesCbObj);

  /** Read-only attributes **/

  /**
   * Returns the unique accountKey passed into the constructor.
   */
  get accountKey;

  /**
   * Returns whether or not the contact provider supports a notion of tags
   * that we can work with.
   */
  get supportsTags;

  /**
   * Returns whether or not we should be reading in changes from this contact provider.
   */
  get isSyncable;

  /**
   * Returns whether or not we're able to write changes to this contact provider.
   */
  get isWritable;

  /**
   * Returns whether or not we need to poll the contact provider for changes, or if we can
   * expect the contact provider to push them on their own.
   */
  get shouldPoll;

  /**
   * Returns the human-readable and user-set name for this connection.  Alias for the
   * displayName preference.
   */
  get displayName;

  /** Writable attributes **/

  /**
   * Returns the JSON object representing the preferences for this Connector.
   */
  get prefs();

  /**
   * Writes a JSON object to the preferences for this Connector.
   *
   * @param aJSONObj the JSON object to write.
   */
  set prefs(aJSONObj);

  /** Instance functions **/

  /**
   * Asynchronous function that tests that we can successfully connect to the
   * contact provider.
   *
   * @returns a Promise.                  
   */
  testConnection: function();

  /**
   * This function will spawn UI to ensure that the user has the right credentials
   * to connect to the contact provider.
   *
   * @returns a Promise.
   */
  authorize: function();

  /**
   * If the contact provider must be polled for updates, this function will be called
   * periodically by Ensemble to perform the polling. Incoming changes should be sent
   * through the aChangesCbObj defined in the constructor.
   *
   * @returns a Promise.
   */
  poll: function();

  /**
   * If the contact provider is writable, writes new records to it.
   *
   * @param aRecordsCollection the records to create. See aRecordsCollection below.
   * @returns a Promise
   */
  createRecords: function(aRecordsCollection);

  /**
   * Reads some or all of the records that exist in this contact provider.
   *
   * @param aIDCollection an optional array of unique IDs for reading in specific records.
   *                      if this array isn't passed, all records should be read.
   * @returns a Promise, which resolves to a RecordsCollection of the read Records.
   */
  readRecords: function([optional] aIDCollection);

  /**
   * If the contact provider is writable, updates some records with new information.
   *
   * @param aRecordsCollection the records to update with. See aRecordsCollection below.
   * @returns a Promise.
   */
  updateRecords: function(aRecordsCollection);

  /**
   * If the contact provider is writable, deletes some records.
   *
   * @param aIDCollection the IDs of the records to delete.
   * @returns a Promise.
   */
  deleteRecords: function(aIDCollection);

  /**
   * These tags functions will only be called if supportsTags is true. If supportsTags
   * is false, they should return Cr.NS_ERROR_NOT_IMPLEMENTED.
   */

  /**
   * If the contact provider is writable, writes new tags to it.
   *
   * @param aTagsCollection the tags to create. See TagsCollection below.
   * @returns a Promise.
   */
  createTags: function(aTagsCollection);

  /**
   * Reads some or all of the tags that exist in this contact provider.
   *
   * @param aTagIDCollection an optional array of unique IDs for reading in specific tags. If
   *                         this isn't passed, all tags are retrieved.
   * @returns a Promise that resolves to a TagsCollection of the read Tags.
   */
  readTags: function([optional] aTagIDCollection);

  /**
   * If the contact provider is writable, updates some tags.
   *
   * @param aTagsCollection the tags to update with. See TagsCollection below.
   * @returns a Promise.
   */
  updateTags: function(aTagsCollection);

  /**
   * If the contact provider is writable, deletes some tags.
   *
   * @param aTagsCollection the tags to delete.
   * @returns a Promise.
   */
  deleteTags: function(aTagsCollection);

  /** Statics **/

  /**
   * Returns whether or not more than one instance of this class can be created.
   */
  static attribute boolean isSingleton;

  /**
   * Returns a chrome:// URL for the icon that represents this Connector.
   */
  static attribute string iconURL;

  /**
   * Returns a human-readable name for the Connector class.
   * Example: "Facebook Connector"
   */
  static attribute string serviceName;

  /**
   * Returns a chrome:// URL for the UI for creating the initial connection for an instance.
   */
  static attribute string createConnectionURI;

  /**
   * Returns a chrome:// URL for the UI for managing the connection for an instance.
   */
  static attribute string managementURI;

  /**
   * Returns a JSON object for the default preferences that an instance should inherit.
   */
  static attribute object defaultPrefs;

  /**
   * Returns a unique ID for this Connector class.
   */
  static attribute string uniqueID;
}
```

## Record Class

A Backbone model that represents a record from a contact provider. Along with the usual Backbone functions, contains the following functions:

```
class Record {
  attribute id;
  Diff diff(aRecord);
  applyDiff(aDiff);
  merge(aRecord);
}
```

## Tag Class

A Backbone model that represents a tag from a contact provider. Along with the usual Backbone functions, contains the following functions:

```
class Tag {
  attribute id;
  /** 
   * Backbone attributes, read via .get:
   *  "displayName"
   */
  aRecordsCollection records
}
```

## RecordsCollection
A Backbone Collection for Records.
## TagsCollection
A Backbone Collection for Tags.

## Callback Objects

The changes callback object is distinct from the perform sync callback object because some connectors do not need to be polled - they'll push additions, changes and removals instantly (the System Address Book, for example).

```
aRecordChangesCbObj = {
  /**
   * If the connector is able to return Record objects for records that were
   * created or updated, they should do that with this function. Deleted records
   * just need to send their IDs.
   * 
   * The CardDAV connector will likely use this. An LDAP connector for a server
   * with persistent search might use this.
   */
  onRecordChanges: function(aConnector, aCreated, aUpdated, aDeletedIDs)

  /**
   * If the connector is only able to return a current snapshot of all of the records
   * that it contains, it should call this function. Ensemble will take care of
   * determining what got created, updated, or removed based on the last snapshot that
   * got taken.
   * 
   * The Facebook connector, for example, will likely use this. An LDAP connector for
   * a server without persistent search might use this.
   */
  onRecordDump: function(aConnector, aRecords);
}
```

## History
* First draft published - October 22nd, 2012