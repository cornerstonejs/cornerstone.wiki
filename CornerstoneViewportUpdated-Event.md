The _CornerstoneViewportUpdated_ event call is emitted every time a viewport property is modified (e.g. via the [setViewport API](setViewport-api).  Typical uses of this event is to update overlays to reflect viewport properties such as zoom, window width and window level

Event Properties:
* viewport - the current [viewport](viewport) properties for this image
* element - the DOM element that is [enabled](enabled-element) for this image
* image - the [image object](image) for this image
* enabledElement - an internal data structure that should not be used 

