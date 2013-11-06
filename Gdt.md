GDT is the main object where official mod add-ons are added to. Most gdt-modAPI methods are called via GDT.x

Even though most of the functionality available via `GDT` is added by the gdt-modAPI, the `GDT` object itself is not defined via the mod but is part of the game itself and offers a number of events that can be consumed via the `GDT.on` method.

## Event keys 
(Greenheart Games consider adding more events in the future, so please tell us if you need some that are not available yet)

```
GDT.eventKeys = {
	gameplay: {
		afterGameReview: 'gameplay.afterGameReview',
		beforeGameReview: 'gameplay.beforeGameReview',
		afterReleaseGame: 'gameplay.afterReleaseGame',
		beforeReleaseGame: 'gameplay.beforeReleaseGame',
		contractFinished: 'gameplay.contractFinished',
		contractStarted: 'gameplay.contractStarted',
		engineFinished: 'gameplay.engineFinished',
		engineStarted: 'gameplay.engineStarted',
		featureFinished: 'gameplay.featureFinished',
		gameDefinitionCanceled: 'gameplay.gameDefinitionCanceled',
		researchCompleted: 'gameplay.researchCompleted',
		researchStarted: 'gameplay.researchStarted',
		salesCalculated: 'gameplay.salesCalculated',
		trainingFinished: 'gameplay.trainingFinished',
		weekProceeded: 'gameplay.weekProceeded'
	},
	ui: {
		dialogOpen: 'ui.dialogOpen',
		dialogClose: 'ui.dialogClose',
		contextMenuShowing: 'ui.contextMenuShowing',
		beforeShowingNotification: 'ui.beforeShowingNotification'
	},
	saves: {
		saving: 'saves.saving',
		loading: 'saves.loading'
	}
};
```

### object members (game code)
members|description
----|----
.on(key, handler)|adds a event listener.
.off(key, handler)|removes a event listener.
.fire(obj, key, data)|fires a event with a given key (can be any string). `obj` is the source of the event which can be accessed via `this` in the handlers, while `data` can be used to pass additional info to handlers.

Example:

This adds a custom event handler that will be called whenever one week passes in the game.
```
var handler = function (e) {
	//custom code which will be called whenever one week passes.
};

GDT.on(GDT.eventKeys.gameplay.weekProceeded, handler);
```

#### Advanced uses

Most of the events pass more information via the parameter passed to the handler and assign a `this` object of interest. If the documentation does not say then it's best to check this out in DEBUG to see what data is available.

`GDT.on`, `GDT.off` and `GDT.fire` can be used for your own custom events as well. just make sure the key used is globally unique.