Pay no attention to this for now. Just some thoughts here that I haven't fully organized yet. Hoping to solidify these soon.

## Connector Manager class

To be used by externals for registration and pref management.
```
class {
  registerConnectorClass(aConnectorClass);
  unregisterConnectorClass(aConnectorClass);
  getConnectorClasses();
  getConnectors();
  getConnector(aAccountKey)
  accountKey createNewConnector(id, aParams);
  saveConnectorParams(aAccountKey, aParams);
  removeConnector(accountKey);
}
```

## Connector Class

To be implemented in order to connect to external contact services.

```
class {
  (constructor): function(aKey, aInittedContactRecordsDBA, aSyncCbObj);
  attribute boolean connected;
  attribute boolean writable;
  attribute boolean supportsGroups;
  attribute boolean attribute isSyncable;
  attribute boolean attribute shouldPoll;
  testConnection: function(aTestConnectCbObj);
  importAll: function(aImportCbObj);
  performSync: function(aPerformSyncCbObj, [optional] aContactIDArray,
                        [optional] aTagIDArray);
  // Statics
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

The sync callback object is distinct from the perform sync callback object because some connectors do not need to be polled - they'll report additions, changes and removals instantly (the System Address Book, for example).

```
aSyncCbObj = {
  onSyncComplete: function(aConnector, aAdded, aChanged, aRemoved)
}
```

```
aTestConncetionCbObj = {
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
aTagRetrievalCbObj = {
  onSuccess: function(aTags),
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