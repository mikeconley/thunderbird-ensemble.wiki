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
  connect: function(aConnectCBObj);
  importAll: function(aImportCBObj);
  performSync: function([optional] aContactIDArray, [optional] aTagIDArray);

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
```
aSyncCb = {
  onSyncComplete: function(aConnector, aAdded, aChanged, aRemoved)
}
```

```
aImportCBObj = {
  onSuccess: function(aRecords, aTags),
  onError: function(aReason),
  [optional] onComplete: function(),
}
```

```
aTagRetrievalCBObj = {
  onSuccess: function(aTags),
  onError: function(aReason),
  [optional] onComplete: function(),
}
```

```
aPerformSyncCBObj = {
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