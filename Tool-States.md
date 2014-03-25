* Disabled - In this state the tool is not connected to the [enabled element](enabled-element) at all.  This is the default for every tool must be changed into one of the other 3 states below for the image to provide any interactivity through the tool.  
* Enabled - In this state the tool is connected to the [enabled element](enabled-element).  Tools in this state will receive the [CornerstoneImageRendered event](CornerstoneImageRendered-Event) so they can draw themselves but will not respond to any input.  This is useful for read-only scenarios where tool data may have been previously created and the user wants to view it but should not be able to modify it.
* Active - In this state the tool will actively respond to user input.  For example, a length measurement tool in this state would create a new length measurement in response to a left click drag with the mouse.  Typically a single tool will be active for a given input mechanism (e.g. left mouse click, touch pan gesture, keypress of the spacebar on the keyboard.
* Inactive - In this state the tool will passively respond to user input.  For example, moving the mouse over a length measurement handle will update the image to highlight the handle.  The user could move the position of the handle by left click dragging but left clicking outside of the handle would not create a new measurement tool.

Developers are responsible for transition tool states based on the needs of their application.  Tool authors must provide an object that conforms to the following api to support state transitions:

***

`function enable(element);`

Parameters:
* element - the DOM node for an [enabled element](enabled-element) to enable the tool on

Returns: nothing

***

`function disable(element);`

Parameters:
* element - the DOM node for an [enabled element](enabled-element) to disable the tool on

Returns: nothing

***

`function activate(element, whichMouseButton);`

Parameters:
* element - the DOM node for an [enabled element](enabled-element) to activate the tool on
* whichMouseButton - the mouse button to activate the tool with:
  * 0 = Mouse wheel
  * 1 = left mouse button
  * 2 = middle mouse button
  * 3 = right mouse button

Returns: nothing

***

`function deactivate(element);`

Parameters:
* element - the DOM node for an [enabled element](enabled-element) to deactivate the tool on

Returns: nothing