In cornerstone, a tool is what makes an image interactive.  A tool has the following characteristics:

1. Responds to user input such as mouse events, touch events or key presses.  These events can happen on the enabled element or on other HTML controls on the page.
2. May modify the viewport settings associated with an enabled element. (e.g. adjust the zoom or pan properties)
3. May draw geometry on the image (e.g. the line in a length measurement)
4. May draw text on the image (e.g. the length in mm of the length measurement)

Due the wide variety of types of images, user preferences, input mechanisms and functionality, there is a wide variety of interaction paradigms used in different medical imaging applications.  Here are some examples to illustrate this:

### Desktop application to view projection radiographs
A desktop application used to only view projection radiographs (e.g. CR or DR) could be designed around using a mouse with a mouse wheel.  The functionality exposed would include adjusting ww/wc, zooming, panning and length measurements.  The mouse wheel would be used to zoom the image. The UI would present a button for the other tools allowing the user to select which one to use the left mouse button for.  For example, the user could press the "WW/WC" button and the adjust the ww/wc but left click dragging.  After this, they could select the "Length" button and left click drag to create a length measurement.

### Tablet application to view projection radiographs
A tablet application used to only view projection radiographs (e.g. CR or DR) could be designed around using touch gestures.  The functionality exposed would include adjusting ww/wc, zooming, panning and length measurements.  The pinch gesture would be mapped to zooming. The UI would present a button for the other tools allowing the user to select which tool to respond to touch dragging events.  For example, the user could press the "WW/WC" button and the adjust the ww/wc by using the touch drag gesture.  After this, they could select the "Length" button and then use the touch drag gesture to draw a length measurement.

### Desktop and tablet application to view CT series
An application used to only view CT series might be designed to support a touch interface or a mouse if present.  The functionality exposed would include selecting ww/wc presets and scrolling through the series.  The mouse wheel would be mapped to change the visible image in the series and the left mouse button would be used to manually adjust the WW/WC through dragging.  There would be a button on the UI for each WW/WC preset - selecting the button would apply the WW/WC preset to the displayed image.  The touch drag gesture would be used to change to different images in the series.

The above examples illustrate just a few of the variances in interaction paradigms even for applications providing just a few features.  Most applications provide much more functionality than this and the interaction paradigm can be much more complex.

Aware of this challenge, cornerstone was intentionally designed to be flexible such that any type of interaction paradigm could be realized on top of cornerstone.  The cornerstone tools library is therefore optional and is even packaged as a separate file so it can be omitted entirely if needed.  