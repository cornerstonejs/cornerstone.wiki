Tools often need to manage state at different scopes - specifically [ImageId specific](ImageIds), [stack specific](Image-Stacks) and [enabled element specific](enabled-element).  A few examples:

1. A length measurement tool could store state in the _ImageId specific_ scope if the measurement only applied to a single [ImageId](ImageIds).  In this case, the length measurement would only appear when its corresponding [ImageId](ImageIds) is visible.  It would not be visible if the user displayed a different [ImageId](ImageIds) in the [enabled element](enabled-element). 
2. A ROI measurement could store state in the _stack specific_ scope if the measurement applied to a [stack of images](Image-Stacks).  In this case, the ROI would maintain its position as the user changed to different [ImageIds](ImageIds) in the stack and recalculate itself.
3. A flag indicating whether or not the tool is active on an enabled image could store state in the _enabled element specific_ scope.  In this case, the tool would be able to keep track if it is enabled on an [enabled element](enabled-element) regardless of which [ImageId](ImageIds) is currently being displayed.

NOTE: There are use cases for a tool to support both _ImageId specific_ or _stack specific_ behavior.  In the examples above, there are situations where _stack specific_ storage is desirable for a length measurement tool as well as _image specific_ behavior for a ROI. 


Additionally, tools need a way to save and restore state to support persistent storage.  For example, it is envisioned that there will be modules capable of parsing formats such as DICOM GSPS, DICOM SR, AIM or proprietary and restoring tool state to display the annotations and measurements stored in those formats.  Likewise, it should be possible to save tool state into these formats.

Given the different scopes of tool state management and 
