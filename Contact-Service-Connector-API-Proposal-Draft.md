## No Plan Survives Battle

Designing an API before you have consumers isn't easy, and I've almost certainly overlooked things or gotten a few things wrong.

But I think it's better to go in with a small kernel of a plan.

Anyhow, this is my disclaimer that this API might change over time. But it's a start.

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
  (constructor): function(aPrefBranch, aInittedContactRecordsDBA, aSyncCbObj);
  attribute boolean supportsGroups;
  attribute boolean isSyncable;
  attribute boolean isWritable;
  attribute boolean shouldPoll;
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