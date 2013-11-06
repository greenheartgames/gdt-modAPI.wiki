`GDT.addEvent` allows you to add events (also referred to as _notification_'s in code) to the game.

Events can be anything from simple popup messages that show at a certain date, to dynamic stories that trigger based on complex logic and have multiple choices and consequences.

### Adding events

You can add an event by calling `GDT.addEvent` and passing in a `event` object.

###Notification object definition

property (__bold__ means mandatory) | description
-----|-----
__id__|globally unique id for this event
isRandom|if set to true then this event will be part of the pool of events that can trigger from time to time (a random event happens every 36 + 48 * random() weeks by default)
date|string in the format of y/m/w referring to a [Date](date)- if specified this event will fire on or after this date
ignoreGameLengthModifier | if set to true, the date specified will not be adjusted based on the game length selected by the player (see [Date](Date) for details)
trigger| `function(company)` a method that can be used to check custom rules to decide if a event should trigger. this method will be queried repeatedly to see if the event should trigger. if the event is not a random event (`isRandom` is false) this will be queried every second.
maxTriggers | (int) specifies the maximum number a event can trigger.
__notification or getNotification__ | property or a  method that gives access to the [Notification](Notification) object defining the actual event UI.
complete|`function(decision)` a callback method that will be called when the user decides on an action inside a [Notification](Notification) - __Note__: for this call to work the `Notification` needs to specify the `sourceId` with the same value as the `id` of the event.

For an event to work properly the object should either have a `date` or a `trigger` method defined, otherwise the event will trigger immediately and possibly repeatedly.