This wiki is intended to be used as a reference for the concepts and API's in cornerstone.  If you are new to cornerstone, we recommend that you start by reviewing the concepts below and then looking at the various [examples](https://rawgit.com/chafey/cornerstone/master/example/index.html) to see how cornerstone is used.

## Concepts
* [Enabled Elements](enabled-element)
* [ImageIds](ImageIds)
* [ImageLoaders](ImageLoader)
* [Image Object](image)
* [Viewport](viewport)
* [Pixel Coordinate System](pixel-coordinate-system)
* [Architecture](architecture)

## API Reference
_Events_
* [CornerstoneImageRendered Event](CornerstoneImageRendered-Event)
* [CornerstoneNewImage Event](CornerstoneNewImage-Event)

_Enable/Disable_
* [enable](enable-api)
* [disable](disable-api)

_Loading Images and Cache Management_
* [loadImage](loadImage-api)
* [loadAndCacheImage](loadAndCacheImage-api)
* [setMaximumSizeBytes](setMaximumSizeBytes-api)
* [getCacheInfo](getCacheInfo-api)
* [purgeCache](purgeCache-api)

_Viewport_
* [displayImage](displayImage-api)
* [setViewport](setViewport-api)
* [getViewport](getViewport-api)
* [fitToWindow](fitToWindow-api)
* [updateImage](updateImage-api)
* [resize](resize-api)

Coordinates
* [pageToPixel](pageToPixel-api)
* [setToPixelCoordinateSystem](setToPixelCoordinateSystem-api)

Pixel Data
* [getStoredPixels](getStoredPixels-api)

_Element Data (Tools)_
* [getElementData](getElementData-api)
* [removeElementData](removeElementData-api)

_Image Loader_ 
* [registerImageLoader](registerImageLoader-api)

_Internal APIs_
* [getEnabledElement](getEnabledElement-api)
* [addEnabledElement](addEnabledElement-api)
* [putImagePromise](putImagePromise-api)
* [getImagePromise](getImagePromise-api)
* [storedPixelDataToCanvasImageData](storedPixelDataToCanvasImageData-api)
* [storedColorPixelDataToCanvasImageData](storedColorPixelDataToCanvasImageData-api)
* [ieVersion](ieVersion-api)
* [generateLut](generateLut-api)
* [drawImage](drawImage-api)
* [event](event-api)
* [getDefaultViewport](getDefaultViewport-api)
* [registerUnknownImageLoader](registerUnknownImageLoader-api)

## Tools

Documentation for tools has moved to [cornerstoneTools wiki](https://github.com/chafey/cornerstoneTools/wiki)
