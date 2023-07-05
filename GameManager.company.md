The `company` object, accessible via `GameManager.company` (when a save game is loaded) provides lots of methods and access to further data.

### Member list (work-in-progress)
member | description
----|----
currentGame|A [Game](Game) object of the game currently in development
currentLevel|integer value between 1 and 4, corresponding to the office that the player is currently in.
gameLog|array of all released games.
notifications|a array of future [Notifications](Notification) to be shown. you can add a [Notification](Notification) object via .push()
activeNotifications|(advanced use) array that can be used to inject Notifications while a event is processing. See [GDT.AddEvent](GDT.AddEvent) for an example.
__methods__|__description__
isGameProgressBetween(low,high)|method to check if a game is currently being developed and the progress of development is between two values (min:0, max:1)
adjustHype(value)|adjust the hype of the current game (if it exists).
adjustCash(value, text)|adjust the available cash of the company
getRandom()|get a random value between 0 and 1 (this uses the games random number generator and the save seed so loading a game and following the same actions will result in the same random numbers) - this is extensively used when random variations are calculated.