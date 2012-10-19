## No Plan Survives Battle

Designing an API before you have consumers isn't easy, and I've almost certainly overlooked things or gotten a few things wrong.

But I think it's better to go in with a small kernel of a plan.

Anyhow, this is my disclaimer that this API might change over time. But it's a start.

## Connector Manager class

To be used by externals for Connector class registration and to manage Connector instances..
```
class {
  /**
   * Register a connector class with Ensemble. This makes the class available for instantiation.
   *
   * @param aConnectorClass - defined below.
   */
  registerConnectorClass: function(aConnectorClass);

  /**
   * Unregister a connector class with Ensemble.
   *
   * @param aConnectorClass - defined below.
   */
  unregisterConnectorClass: function(aConnectorClass);

  /**
   * A getter that returns a collection of Connector Classes, sorted alphabetically by their serviceName.
   *
   * @param aConnectorClass - defined below.
   */
  get connectorClasses;

  /**
   * A getter that returns a collection of all instantiated Connectors, sorted alphabetically
   * by their displayName.
   */
  get connectors;

  /**
   * Returns the instantiated Connector with the accountKey aAccountKey.
   *
   * @param aAccountKey the accountKey associated with a particular Connector.
   * @returns the Connector instance associated with aAccountKey.
   */
  getConnector(aAccountKey)

  /**
   * Instantiates and returns a new Connector with its params set with aParams. Adds it
   * to the pool of Connectors feeding records into Ensemble.
   *
   * @param aServiceID the service ID of the Connector Class you'd like to instantiate.
   * @param aParams the parameters to feed into the instances' preferences branch.
   * @returns the newly created Connector instance.
   */
  createNewConnector(aServiceID, aParams);

  /**
   * Removes a Connector from the pool of Connectors feeding records into Ensemble.
   * Clears its preferences branch, and deletes the instance.
   *
   * @param aConnector the Connector instance to remove.
   */
  removeConnector(aConnector);
}
```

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
   * @param aInittedContactRecordsDBA the database interaction layer that the connector can use to
   *                                  easily read and write their cached records.
   * @param aSyncCbObj the callback object that should be called when changes are coming in from
   *                   the contact provider. Defined in more detail in the next section. Can be
   *                   null if isSyncable is false.
   */
  (constructor): function(aAccountKey, aInittedContactRecordsDBA, aSyncCbObj);

  /** Read-only attributes **/

  /**
   * Returns whether or not the contact provider supports the notion of contact groups
   * that we can work with.
   */
  get supportsGroups;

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
   * @param aTestConnectCbObj the object that will receive success or error events
   *                          for the connection. Defined below.                    
   */
  testConnection: function(aTestConnectCbObj);
  authorize: function(aAuthCbObj);

  createRecords: function(aCreateRecordsCbObj, aRecordsCollection);
  readRecords: function(aReadRecordsCbObj, [optional] aIDCollection);
  updateRecords: function(aUpdateRecordsCbObj, aRecordsCollection);
  deleteRecords: function(aDeleteRecordsCbObj, aIDCollection);

  createTags: function(aCreateTagsCbObj, aTagsCollection);
  readTags: function(aReadTagsCbObj);
  updateTags: function(aUpdateTagsCbObj, aTagsCollection);
  deleteTags: function(aDeleteTagsCbObj, aTagsCollection);

  /** Statics **/
  static attribute boolean isSingleton;
  static attribute string iconURL;
  static attribute string serviceName;
  static attribute string createConnectionURI;
  static attribute string managementURI;
  static attribute object defaultPrefs;
  static attribute string uniqueID;
}
```

## Callback Objects

The sync callback object is distinct from the perform sync callback object because some connectors do not need to be polled - they'll push additions, changes and removals instantly (the System Address Book, for example).

```
aSyncCbObj = {
  onSyncComplete: function(aConnector, aAdded, aChanged, aRemoved)
}
```

```
aTestConnectionCbObj = {
  onSuccess: function(),
  onError: function(aReason),
  [optional]: onComplete: function(),
}
```

```
aImportCbObj = {
  onSuccess: function(aRecords, aTags),
  onError: function(aReason),
  [optional] onComplete: function(),
}
```

```
aPerformSyncCbObj = {
  onError: function(aReason),
  [optional] onComplete: function(),
}
```