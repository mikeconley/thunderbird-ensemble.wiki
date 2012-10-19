## No Plan Survives Battle

Designing an API before you have consumers isn't easy, and I've almost certainly overlooked things or gotten a few things wrong.

But I think it's better to go in with a small kernel of a plan.

Anyhow, this is my disclaimer that this API might change over time. But it's a start.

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
   * @param aSimpleCbObj the object that will receive success or error events
   *                     for the connection. Defined below.                    
   */
  testConnection: function(aSimpleCbObj);

  /**
   * This function will spawn UI to ensure that the user has the right credentials
   * to connect to the contact provider.
   *
   * @param aSimpleCbObj the object that will receive authorization events. Defined below.
   */
  authorize: function(aSimpleCbObj);

  /**
   * If the contact provider must be polled for updates, this function will be called
   * periodically by Ensemble to perform the polling. Incoming changes should be sent
   * through the aChangesCbObj defined in the constructor.
   *
   * This function should never block.
   *
   * @param aSimpleCbObj should be called when the polling either completes or fails.
   *                     Defined in more detail below.
   */
  poll: function(aSimpleCbObj);

  /**
   * If the contact provider is writable, writes new records to it.
   *
   * @param aCreateRecordsCbObj the callback object that will have functions called on it
   *                            depending on the outcome of the write operation. Defined in
   *                            more detail below.
   * @param aRecordsCollection the records to create. See aRecordsCollection below.
   */
  createRecords: function(aCreateRecordsCbObj, aRecordsCollection);

  /**
   * Reads some or all of the records that exist in this contact provider.
   *
   * @param aReadRecordsCbObj the callback object that will have functions called on it
   *                          depending on the outcome of the read operation. Defined in
   *                          more detail below.
   * @param aIDCollection an optional array of unique IDs for reading in specific records.
   *                      if this array isn't passed, all records should be read.
   */
  readRecords: function(aReadRecordsCbObj, [optional] aIDCollection);

  /**
   * If the contact provider is writable, updates some records with new information.
   *
   * @param aUpdateRecordsCbObj the callback object that will have functions called on it
   *                            depending on the outcome of the update operation.
   *                            Defined in more detail below.
   * @param aRecordsCollection the records to update with. See aRecordsCollection below.
   */
  updateRecords: function(aUpdateRecordsCbObj, aRecordsCollection);

  /**
   * If the contact provider is writable, deletes some records.
   *
   * @param aDeleteRecordsCbObj the callback object that will have functions called on it
   *                            depending on the outcome of the delete operation.
   *                            Defined in more detail below.
   * @param aIDCollection the IDs of the records to delete.
   */
  deleteRecords: function(aDeleteRecordsCbObj, aIDCollection);


  /**
   * These tags functions will only be called if supportsTags is true. If supportsTags
   * is false, they should return Cr.NS_ERROR_NOT_IMPLEMENTED.
   */

  /**
   * If the contact provider is writable, writes new tags to it.
   *
   * @param aCreateTagsCbObj the callback object that will have functions called on it
   *                         depending on the outcome of the create operation. Defined in
   *                         more detail below.
   * @param aTagsCollection the tags to create. See aTagsCollection below.
   */
  createTags: function(aCreateTagsCbObj, aTagsCollection);

  /**
   * Reads some or all of the tags that exist in this contact provider.
   *
   * @param aReadTagsCbObj the callback object that will have functions called on it
   *                       depending on the outcome of the read operation. Defined in
   *                       more detail below.
   */
  readTags: function(aReadTagsCbObj);

  /**
   * If the contact provider is writable, updates some tags. This probably just means
   * renaming them.
   *
   * @param aUpdateTagsCbObj the callback object that will have functions called on it
   *                         depending on the outcome of the update operation.
   *                         Defined in more detail below.
   * @param aTagsCollection the tags to update with. See aTagsCollection below.
   */
  updateTags: function(aUpdateTagsCbObj, aTagsCollection);

  /**
   * If the contact provider is writable, deletes some tags.
   *
   * @param aDeleteTagsCbObj the callback object that will have functions called on it
   *                         depending on the outcome of the delete operation.
   *                         Defined in more detail below.
   * @param aTagsCollection the tags to delete.
   */
  deleteTags: function(aDeleteTagsCbObj, aTagsCollection);

  assignTags: function(aAssignTagsCbObj, aTagsCollection, aRecordsCollection);
  unassignTags: function(aUnassignTagsCbObj, aTagsCollection, aRecordsCollection);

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

## Callback Objects

The changes callback object is distinct from the perform sync callback object because some connectors do not need to be polled - they'll push additions, changes and removals instantly (the System Address Book, for example).

```
aRecordChangesCbObj = {
  onRecordChanges: function(aConnector, aCreated, aUpdated, aDeleted)
}
```

```
aSimpleCbObj = {
  onSuccess: function(),
  onError: function(aReason),
  [optional]: onComplete: function(),
}
```

aCreateRecordCbObj
aReadRecordsCbObj
aUpdateRecordsCbObj
aDeleteRecordsCbObj
aCreateTagsCbObj
aReadTagsCbObj
aUpdateTagsCbObj
aDeleteTagsCbObj


```
aPollCbObj = {
  onError: function(aReason),
  [optional] onComplete: function(),
}
```

## Record Class
## Tag Class
## aIDCollection
## aRecordsCollection
## aTagsCollection
