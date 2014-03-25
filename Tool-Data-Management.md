Tools often have data associated with them.  For example, a length measurement tool might need to keep track of the starting and ending (pixel coordinates)[Pixel-Coordinate-System] of the length measurement and which [ImageId](ImageIds) it is associated with.  The cornerstone tools library addresses this by providing the following API functions for the tool to call to access the tool specific data for the enabled image the tool is handling an event for:

***

The _addToolState_ api call is used to add tool specific data to the tool data context associated with an [enabled element](enabled-element)

`function addToolState(element, toolType, data)`

Parameters:
* element - the DOM element that has been [enabled](enabled-element) (DOM node)
* toolType - a unique string identifying this tool data.  This needs to be unique to avoid conflicts with other tools so consider using a GUID, project name or other strings as part of the toolType.
* data - a javascript object to add to the tool data context for this [enabled](enabled-element)

Returns: nothing

***

The _getToolState_ api call is used to get tool specific data for the tool data context associated with an [enabled element](enabled-element)

`function getToolState(element, toolType)`

Parameters:
* element - the DOM element that has been [enabled](enabled-element) (DOM node)
* toolType - a unique string identifying this tool data.  This needs to be unique to avoid conflicts with other tools so consider using a GUID, project name or other strings as part of the toolType.

Returns: a javascript object added previously via the _addToolState_ API  for this [enabled](enabled-element)

Tools often need to manage data at different scopes - specifically _ImageId specific_, _stack specific_,  _enabled element specific_ and _global_.  A few examples:

1. A length measurement tool could store state in the _ImageId specific_ scope if the measurement only applied to a single [ImageId](ImageIds).  In this case, the length measurement would only appear when its corresponding [ImageId](ImageIds) is visible.  It would not be visible if the user displayed a different [ImageId](ImageIds) in the [enabled element](enabled-element). 
2. A ROI measurement could store state in the _stack specific_ scope if the measurement applied to an [image stack](Image-Stacks).  In this case, the ROI would continue to be visible as the user changed to different [ImageIds](ImageIds) within the stack.
3. A flag indicating whether or not the tool is active on an enabled image could store state in the _enabled element specific_ scope.  In this case, the tool would be able to keep track if it is enabled on an [enabled element](enabled-element) regardless of which [ImageId](ImageIds) is currently being displayed.
4. A flag indicating whether or not the tool is active on all enabled images could store this state in the _global_ scope.  In this case, a window/level tool could be selected (via a button) and would be made the active tool for all visible enabled images.

NOTE: There are use cases for a tool to support both _ImageId specific_ or _stack specific_ behavior.  In the examples above, there are situations where _stack specific_ storage is desirable for a length measurement tool as well as _image specific_ behavior for a ROI. 

NOTE: There may also be a difference between the state used during creation of a tool and persistence of that tool.  For example, a stack specific tool could be created but when saved, saves it as image specific using the currently visible imageId.  One could also envision a viewer requiring that the user explicitly "save" the tool on a given slice at which time it captures the ImageId for persistence.  While cornerstone should support these kind of scenarios, they are higher level issues and may not supported explicitly.

Additionally, tools need a way to save and restore state to support persistent storage.  For example, it is envisioned that there will be modules capable of parsing formats such as DICOM GSPS, DICOM SR, AIM or proprietary and restoring tool state to display the annotations and measurements stored in those formats.  Likewise, it should be possible to save tool state into these formats.

### DICOM GSPS Restore and Save Workflow

A very simple DICOM Study Viewer displaying a CT Study with 1 series of 10 CT images and one GSPS instance.  The GSPS has information about drawing a rectangle on image #2.

1. User is at study worklist and clicks a study view
2. Viewer obtains list of seriesUids and instanceUids with SopClassUid for the selected studyUid
3. Viewer finds one GSPS instance (based on SopClassUid) and fetches it from the server
4. Viewer parses the GSPS instance and sees a rectangle for image #2.  It creates a javascript object from the GSPS instance that contains the information needed by the rectangle tool.
5. Viewer determines that a single CT series exists and creates a single enabled image to display it.
6. Viewer calls enable on the newly created element showing image #1.  cornerstone fetches and displays image #1
7. Viewer calls TBD api call to add the image #2 rectangle to the tool state context
8. User scrolls the stack to image #2, cornerstone emits the CornerstoneImageUpdated event
9. The rectangle tool CornerstoneImageUpdated event handler function is called and it looks in the tool state for any data related to this new imageId.  It finds the rectangle object created in step 4 and set in step 7 and renders it on the screen
10. User uses the left mouse button to move the rectangle to a new location.
11. User scrolls the stack to image #3, cornerstone emits the CornerstoneImageUpdated event
12. The rectangle tool CornerstoneImageUpdated event handler function is called and it looks in the tool state for any data related to this new imageId.  It doesn't find anything so nothing is rendered
13. User clicks "Save" button to save the annotations associated with this study
14. Viewer gets the tool state context and iterates over it looking for rectangle objects.  It finds the rectangle on image #2 (that was moved by the user in step #10), creates a new GSPS object and saves it to the server

### Issues

* It is possible that some persistent formats won't support stack specific scope.
* It is possible that a persistent format has an annotation that is to be shared between multiple ImageIds but they want to show additional ImageIds in the stack that are not related.  (e.g. annotation is shared between first 5 images in a 10 image stack).  This seems like a fringe case and might make things more complex - we won't explicitly support it although it would be nice if such a scenario was possible with cornerstone
* We may want to introduce the concept of a StackId to uniquely identify a collection of ImageIds.  NOTE that DICOM doesn't have a strong concept of a stack - images with the same SeriesUID are often stacked, but they may also be split up (e.g. MRI multi-echo series, CT multi-phase series, multi-frame instances in the same series, etc).

### Some thoughts on the design

* A tool state context is used to manage state across multiple enabled images.  This allows tool data to be shared between several different enabled images each of which could display the same ImageId (and therefore the same tool data).  Likewise, if one wanted to display the same ImageId in different enabled elements but not share tool state, separate tool state contexts could be used. 
* a default tool state context should be created by cornerstone which is automatically used by enabled elements.  The developer would only need to create and setup tool state contexts if they needed more than one. (NOTE: doing this is certainly more convenient but does increase the chance of someone sharing tool state contexts when they shouldn't.  For example - if images from two different patients are displayed simultaneously, you probably wouldn't want a save of the tool context to include tool date from both patients)
* The most common scope is _ImageId specific_.  We may want to initially just implement this as it is simpler.
* We could punt on the whole _stack specific_ scope and leave it up the tools to handle.  It should be possible to do with cornerstone, but not explicitly supported.
* We may just need a simple opaque state management system that lets a tool store whatever it wants.  This would definitely be the simplest thing to implement and most flexible, but we would lose out on consistency between state management strategies between tools.
* It occurred to me that doing anything stack related requires that we formally introduce the concept of a stack in cornerstone.  This may be tricky as there a different ways of handling stacks and there may not be a design that is both simple and meets everyones needs.
* It might make sense to make an architecture layer layer that handles image specific tools and another higher level architectural layer that introduces the concept of stacks and tools that are stack aware.  This would allow us to provide image specific tools (which everyone needs and is fairly straightforward) and give a developer an option to use our stack paradigm or a completely different one (and still benefit from our image specific tools).