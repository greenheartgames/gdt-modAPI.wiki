The `Notification` object is the central way to define what is shown in a popup-message.

### Definition

property (bold means mandatory) | description
----|----
__header__|the header/caption text for the message.
__text__|the text for the Notification (see advanced text uses further below).
buttonText|(default: OK) the button text or texts for the message.
weeksUntilFired | (default: 0) the delay in weeks (float) when the notification should actually be displayed.
image | the image or images shown to the left of the notification window (image needs to be 200x200)
options | array of button texts to give multi-choice options (__between 2 and 3__)
sourceId | __required when using options__ - the `id` of the event that should be notified when an option is selected. If this is not specified or a match is not found options won't do anything.