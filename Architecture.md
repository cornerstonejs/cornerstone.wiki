Some miscellaneous thoughts on the architecture

* Leverage other libraries where possible to minimize the amount of code to maintain and debug
* No web-app framework shall be utilized such as backbone, angular.js, ember, meteor or knockout.js.  Cornerstone is focused on a layer lower than these frameworks and should not need them.  Cornerstone should be useable with these frameworks though and possibly include adapters that make it easier to use in those frameworks.
* Prefer small simple libraries to bigger ones. (e.g. jQuery is too big)
* Do not use libraries that force dependencies on users of the library.  For example, it should be possible for an app that uses a different version of a library than cornerstone to work properly
* It should be possible for an app and cornerstone to share the same library (as long as the version is supported by cornerstone)
* Asynchronous APIs should leverage the deferred pattern to return promises that callers can use to properly handle success and failure conditions.  The excellent [Cujo.js when library](https://github.com/cujojs/when) has [great documentation](https://github.com/cujojs/when/wiki) about this (and will probably be used by cornerstone along with other cujo.js libraries such as [rest](https://github.com/cujojs/rest) and [curl](https://github.com/cujojs/curl))
* The API should present a simplified view of the medical imaging domain to make it easier for developers to work with.  For example, pixel data could be returned in modality units (e.g. hounsfield for CT) so the developer doesn't have to deal with applying rescale slope/intercept, masking pixel padding value, applying luts or dealing with overlays in the upper bits of the pixel.  Color images would always be returned as RGB.
* Cornerstone should avoid pollution of the global name space through proper use of the [javascript module pattern](http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html).  Integration with other javascript module designs such as [AMD](http://en.wikipedia.org/wiki/Asynchronous_module_definition) and [CommonJS](http://wiki.commonjs.org/wiki/CommonJS) should be possible but not required.

Layers
------
Still thinking through this, but the following layers are starting to emerge:

* CornerstoneCore - core logic to deal with rendering images - VOI LUT, etc.
* Cornerstone - This layer users CornerstoneCore and provides an API for web developers to use to display images
* ImageLoaders - This layer includes all ImageLoader plugins that allow cornerstone to communicate with different image archives using different protocols.  A user of cornerstone could use one of the ImageLoaders included with cornerstone or write there own.
* Tools - A set of common tools such as window/level, zoom, pan, scroll, measurement, etc that can be added to a cornerstone image.  These tools are optional and not required to use cornerstone allowing a web developer to create their own interaction paradigm if required.
* Cornerstone Server - A server which returns pixel data to cornerstone in a high performance manner.  This layer is not required and may not even be needed depending upon how well WADO performs or perhaps we can extend an existing DICOM server like orthanc or dcm4chee to meet our performance needs.
