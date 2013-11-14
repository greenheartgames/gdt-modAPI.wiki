Add a custom research item to the game...

Example

```
GDT.addResearchItem(
	{
		id: "Swift Loading",
		name: "Swift loading".localize(),
		v: 4,
		canResearch: function (company) {
			return LevelCalculator.getMissionLevel('Level Design') > 5 //The 'Level Design' level has to 6 or higher
		},
		category: "Level Design",
		categoryDisplayName: "Level Design".localize()
	});
```

###Research object

member (bold is mandatory) | description
----|----
__id__ | globally unique id
__name__ | display name
__v__| the technology level of the research
__category__| the category the research belongs to
__categoryDisplayName__| almost the same as the normal category property, but this category your research will be placed when you create a custom engine
### Notes

* All properties are required.
* The v property only accepts the following values: `1, 2, 4, 6, 8, 10, 12, 14`