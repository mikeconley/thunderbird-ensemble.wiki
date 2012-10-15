Pay no attention to this for now. Just some thoughts here that I haven't fully organized yet. Hoping to solidify these soon.

## Connector Manager class

To be used by externals for registration and pref management.
```
class {
  registerConnectorClass(id, aConnectorClass);
  unregisterConnectorClass(id);
  getConnectorClasses();
  getConnectors();
  getConnector(aAccountKey)
  accountKey createNewConnector(aParams);
  saveConnectorParams(aAccountKey, aParams);
  removeConnector(accountKey);
}
```

## Connector Class

To be implemented in order to connect to external contact services.

```
class {
  (constructor): function(aKey, aInittedContactRecordsDBA, aSyncCbObj);
  attribute boolean connected
  attribute boolean writable
  attribute boolean supportsGroups
  connect: function(aConnectCbObj);
  importAll: function(aImportCbObj);
  performSync: function(aPerformSyncCbObj, [optional] aContactIDArray,
                        [optional] aTagIDArray);

  /** STATICS **/

  /**   UI **/
  static attribute createConnectionURI
  static attribute managementURI

  /**   SYNCING **/
  static boolean attribute isSyncable
  static boolean attribute shouldPoll
  static attribute defaultPrefs;
  static boolean attribute isSingleton;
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



## Example usage

### Importing
```
let provider = new GoogleContactsConnector("account1");

let onSuccessfulConnect = function() {
  provider.importAll({
    onSuccess: function(aRecords, aTags) {
    },
    onError: function(aReason) {
    }
  });
}

provider.connect({
  onSuccess: onSuccessfulConnect,
  onError: function(aReason) {
    // ... Handle a problem.
  }
});

```