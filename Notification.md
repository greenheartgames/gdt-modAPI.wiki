The `Notification` object is the central way to define what is shown in a popup-message.

Creating the object

`new Notification(header, text, buttonText, weeksUntilFired)`
or `new Notification({})` where `{}` object defines properties as listed below.

### Properties

property (bold means mandatory) | description
----|----
__header__|the header/caption text for the message.
__text__|the text for the Notification (can include {n} to define multiple screens at once - see advanced uses below).
buttonText|(default: OK) the button text or texts for the message.
weeksUntilFired | (default: 0) the delay in weeks (float) when the notification should actually be displayed.
image | the image or images shown to the left of the notification window (image needs to be 200x200)
options | array of button texts to give multi-choice options (__between 2 and 3__)
sourceId | __required when using options__ - the `id` of the event that should be notified when an option is selected. If this is not specified or a match is not found options won't do anything.

### Methods
The `Notification` object also defines utility methods which can be used to define what should happen __after__ a notification is displayed.

method | description
----|----
adjustCash | `function({amount:value, label:label})` - adjusts the cash of the company and provides a label text which will show up in the animated cash log
adjustHype | `function({amount:value})` - adjusts the hype of the current game
adjustFans | `function({amount:value})` - adjusts the fans of the company
setFlag| `function({key:key, value:value})` - sets a custom flag on the `company.flags` collection. (accessible via `GameManager.company.flags[key]`)
split | (advanced use only) - splits a Notification that uses {n} into separate Notification objects.