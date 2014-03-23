The tools are currently being designed - this page captures my notes on the design goals and issues

Design goals for tools:
* Tools will draw themselves using HTML5 Canvas calls
* Tools usually work in the [Pixel Coordinate System](pixel-coordinate-system) and it should be easy for them to draw with canvas in that coordinate system.  
* A cornerstone tools library should provide functionality to make it easier to write tools - but use of such functionality should not be required.  For example:
  * drawing "handles" which can adjust measurement tools
  * drawing text so it doesn't overlap the measurement itself (maybe with a line connecting it to an anchor on the measurement)
  * Text that stays the same size regardless of the viewport scale

Some issues with the current implementation:
* The tools are currently using jquery mainly for mouse event handling.  We may want to capture the events ourself and drop jquery to minimize dependencies.
* The canvas context that is passed to the tools via the CornerstoneImageRendered event is already setup to be in the [Pixel Coordinate System](pixel-coordinate-system).  This is convenient for developers but has a few issues
  * A tool could potentially alter the canvas context transformation matrix while rendering and not reset it. This would cause subsequent tools to render incorrectly.  A possible fix here is to have the tools call a function to reset the transformation matrix to the [Pixel Coordinate System](pixel-coordinate-system) before rendering.  Will need to test how much overhead this would have (I suspect it will be low)
* Tool specific data associated with an enabled element is currently managed by the tool itself.  This data can be cleaned up by explicitly disabling the tool, but memory leaks will occur if this is not done.  There is probably a better way to manage this data and ensure it is cleaned up.
* Currently just have an enable and disable.  Disable completely removes the tool - we should have another function to keep the drawn tools around but unhook the mouse button so new ones are not created
* Zoom tool should center the zoom where the mouse button is
* We should make the tools configurable to support a few different interaction paradigms
  * Whether rolling the mouse wheel forward zooms you in or out
  * Whether moving up zooms you in or zooms you out
  * Mapping of horizontal/vertical movements to window width/window center
  * Mouse wheel up to scroll/cine forward or back
* No plumbing for persistent tools.  You should be able to have more than one length measurement on the screen at the same time (and be able to delete or move them)
* No plumbing for image specific tools.  If you scroll to the next image, the measurement stays on the screen.  This is desired in some cases, but not all.
* No support for touch devices.  The same code logic should be sharable between mouse and touch based interactions