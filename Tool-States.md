

* Disabled - In this state the tool is not connected to the [enabled element](enabled-element) at all.  This is the default for every tool and must be changed by the user
* Enabled - In this state the tool is connected to the [enabled element](enabled-element).  Tools in this state will receive [CornerstoneImageRendered events](CornerstoneImageRendered-Event) so they can draw themselves but will not respond to any input.
* Active - In this state the tool will actively respond to user input.  For example, a length measurement tool in this state would create a new length measurement in response to a left click drag with the mouse.
* Inactive - In this state the tool will passively respond to user input.  For example, moving the mouse over a length measurement handle will update the image to highlight the handle.  The user could move the position of the handle by left click dragging but left clicking outside of the handle would not create a new measurement tool.