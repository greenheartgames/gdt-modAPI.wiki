GDT is the main object where official mod add-ons are added to. Most gdt-modAPI methods are called via GDT.x

Even though most of the functionality available via `GDT` is added by the gdt-modAPI, the `GDT` object itself is not defined via the mod but is part of the game itself and offers a number of events that can be consumed via the `GDT.on` method.

## Event keys 
(Greenheart Games consider adding more events in the future, so please tell us if you need some that are not available yet)

```
GDT.eventKeys = {
	gameplay: {
		afterGameReview: 'gameplay.afterGameReview', //{ company, game, reviews}
		beforeGameReview: 'gameplay.beforeGameReview', //{ company, game}
		afterReleaseGame: 'gameplay.afterReleaseGame', //{company, game}
		beforeReleaseGame: 'gameplay.beforeReleaseGame', //{company, game}
		contractFinished: 'gameplay.contractFinished',//{company, contract}
		contractStarted: 'gameplay.contractStarted',//{company, contract}
		engineFinished: 'gameplay.engineFinished',//{company, engine}
		engineStarted: 'gameplay.engineStarted',//{company}
		featureFinished: 'gameplay.featureFinished',//{company, feature}
		gameDefinitionCanceled: 'gameplay.gameDefinitionCanceled',//{company}
		researchCompleted: 'gameplay.researchCompleted',//{company, researchItem}
		researchStarted: 'gameplay.researchStarted',//{company, researchItem}
		salesCalculated: 'gameplay.salesCalculated',//{company, game}
		trainingFinished: 'gameplay.trainingFinished',//{staff, training}
		weekProceeded: 'gameplay.weekProceeded',//{company}
		staffApplicantsGenerated:'gameplay.staffApplicantsGenerated',//{applicants, settings, rng}
		staffHired: 'gameplay.staffHired',//{character, applicant}
		staffFired: 'gameplay.staffFired'//{character}
	},
	ui: {
		dialogOpen: 'ui.dialogOpen',
		dialogClose: 'ui.dialogClose',
		contextMenuShowing: 'ui.contextMenuShowing',
		beforeShowingNotification: 'ui.beforeShowingNotification'
	},
	saves: {
		saving: 'saves.saving',
		loading: 'saves.loading',
		loaded: 'saves.loaded',
		newGame: 'saves.newGame'
	},
	mod: {
		loaded: 'mod.loaded',
		loadError: 'mod.loadError',
		allLoaded: 'mod.allLoaded'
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

### Settings tabs
Since v1.6.8 of the game you can use `GDT.addSettingsTab(title, content)` to add a tab under the games settings menu. The content should be a jQuery element with the HTML content that you want to display within the tab.

Note:
If you are using the old UltimateLib's `UltimateLib.Configuration.addTab` feature, this will now automatically use the above method to add content to the settings panel.

#### Advanced uses

Most of the events pass more information via the parameter passed to the handler and assign a `this` object of interest. If the documentation does not say then it's best to check this out in DEBUG to see what data is available.

`GDT.on`, `GDT.off` and `GDT.fire` can be used for your own custom events as well. just make sure the key used is globally unique.