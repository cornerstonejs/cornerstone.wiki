In cornerstone, an _enabled element_ is an HTML DOM node (typically a DIV) which cornerstone displays an interactive medical image inside of.  To display an image, a web developer needs to do the following:

1. Reference the cornerstore javascript file in the web page
2. Reference the [image loader](https://github.com/chafey/cornerstone/wiki/ImageLoader) that you will be using the web page
3. Add an element to the DOM that he wishes to display interactive medical images in
4. Use CSS to position the element on the page along with the desired width and height
5. Instruct cornerstone to display an interactive image in the element for an [ImageId](ImageIds).  This can be done with javascript via the [enable api call](enable-api) or via [markup embedded in the HTML](markup)

Building on this, a web developer could optionally do the following:

1. Specify [Viewport](viewport) parameters such as window width/window center, zoom and pan.  This can be done via [markup embedded in the HTML](markup) or with javascript via the [setViewport api call](setViewport-api)
2. Listen for the [CornerstoneImageRendered event](CornerstoneImageRendered-Event)so it can draw on the image (e.g. annotations)
3. Listen to the [CornerstoneViewportUpdated event](CornerstoneViewportUpdated-Event)event so it can be aware of changes to the images [Viewport](viewport) properties
4. Implement a custom [ImageLoader](ImageLoader) that can retrieve images from a web server 

You may also want to include the [Cornerstone Tools Library](https://github.com/chafey/cornerstoneTools) for ready to go tools such as ww/wc, pan, zoom and measurements.