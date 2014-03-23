The _CornerstoneImageRendered_ event call is emitted every time the image is redrawn by cornerstone.  This event includes with it information that can be used to [render geometry](Drawing-Geometry-With-Tools) on top of the image (e.g. annotations) and/or [render text](Drawing-Text-With-Tools).

Event Properties:
* canvasContext - the canvas context for this image.  Note that the context properties should be reset before drawing into them (see below)
* viewport - the current [viewport](viewport) properties for this image
* image - the [image object](image) for this image
* element - the DOM element that is [enabled](enabled-element) for this image
* enabledElement - an internal data structure that should not be used 

Note: Cornerstone uses the generic DOM events mechanism to emit this event.  Since the canvas context is supplied as part of this event and there may be multiple listeners, it is possible for a listener to alter the state of the canvas context thus effecting the other listeners.  It is therefore prudent to explicitly set the canvas context state in your event handler.  TODO: We should try to find a way to solve this...

TODO: Remove enabledElement


