Add a custom research item to the game...

Example

```
GDT.addResearchItem({
    id: "Swift Loading",
    name: "Swift loading".localize(),
    v: 4,
    canResearch: function (company) {
        return LevelCalculator.getMissionLevel('Level Design') > 5 // The 'Level Design' level has to 6 or higher
    },
    category: "Level Design",
    categoryDisplayName: "Level Design".localize()
});
```

### Research object

member | description
----|----
__id__ | globally unique id
__name__ | display name
__v__| the technology level of the research
pointsCost* | The number of research points that the research item costs
pointsCostAdjustment | The offset from the points cost lookup table below
duration* | The time it takes (in milliseconds) to research the item.
__category__| the category the research belongs to, must be: "Genera", "Dialogs", "AI", "Level Design", "Gameplay", "Engine", "Story/Quests", "Sound", "Graphic", or "World Design"
__categoryDisplayName__| almost the same as the normal category property, but this category your research will be placed when you create a custom engine

__V value__ | Points Cost | Duration | Dev Cost | Engine Points | Engine Cost
----|----|----|----|----|----
__1__ | 10 | 8 | 20K | 10 | 10K
__2__ | 15 | 10 | 40K | 15 | 30K
__4__ | 40 | 12 | 120K | 30 | 50K
__6__ | 80 | 14 | 180K | 40 | 100K
__8__ | 100 | 16 | 400K | 80 | 140K
__10__ | 150 | 20 | 600K | 120 | 180K
__12__ | 250 | 25 | 1.2M | 200 | 350K
__14__ | 300 | 30 | 1.6M | 300 | 500K

### Notes

* Bolded properties are required.
* `*` fields are required when `v` is not provided