##Creating your mods

If you want to mod the game, create your own mod package and copy it into ./mods

A mod package requires at least two files. A package.json file describing the package and a corresponding _main_ JavaScript file:

Example:

```
{
	"id" : "myMod",
	"name" : "My Mod",
	"version: "0.1.0",
	"author":"John Doe <john@example.com>",
	"description" : "Example Mod",
	"url" : "http://www.example.com",
	"main" : "./myScript",
	"dependencies" : {
		"gdt-modAPI":"0.1.x"
	}
}
```

__Note__:

* id, name, version, author, description and main are all required fields.
* you can also specify a url to your mod's website
* dependencies to other mods can be defined in the dependencies object, this is modelled after the [package.json guide](http://package.json.nodejitsu.com/). By default you probably want to include the dependency to the `gdt-modAPI 0.1.x`. There is no auto-install of dependencies but we use this info to figure out what mods to load first.

Then, you can simply deploy the package.json and the myScript.js file in a sub-directory under ./mods

Currently (until we have a modding UI integrated), you also have to register it manually under ./mods/modConfig.js for the mod to load.

If you find the need to change/adapt a specific method in the games code, check first if there is support in this API.

If there is no support but it fits well as a general purpose method for other mods consider forking the API to implement it and then create a pull request.

If it doesn't fit for other mods you can hijack the method to add your own behaviour:

```
var originalMethod = GDT.foo;
var bar = function(){
	//add your custom code
	originalMethod();//if appropriate, call the original logic
};

GDT.foo = bar;//assign your custom method over the original.
```

If you want your mod to work with others be very careful on how you change behaviors like this. Please also note that excessive copying of code from the original source is against the Modding Agreement.