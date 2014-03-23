The _CornerstoneViewportUpdated_ event call is emitted every time a viewport property is modified (e.g. via the [setViewport API](setViewport-api)

Event Properties:
* viewport - the current [viewport](viewport) properties for this image
* image - the [image object](image) for this image
* element - the DOM element that is [enabled](enabled-element) for this image

TODO: I am not sure we need this since CornerstoneImageRendered provides the same information.  I forget why I added this but it seemed important at the time...
