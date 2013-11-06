`GDT.getDataStore` can be used to persist mod-specific data for both save-game specific data and game-wide settings.

Usage is fairly simply.

```
var dataStore = GDT.getDataStore("my-plugin-id");
```

Then you can use `dataStore.data` to access save-game specific data and `dataStore.settings` to access game-wide settings.

Both `data` and `settings` objects are simply JS objects that will be persisted via JSON automatically when saving/loading games.

Example to check for a custom flag you can just use:
```
dataStore.data.myFlag;
```

to set the same flag you can use
```
dataStore.data.myFlag = true;
```

__Note__ Data written to `data` while no game is loaded will vanish in nirvana. Only rely on that when a game is loaded/running.