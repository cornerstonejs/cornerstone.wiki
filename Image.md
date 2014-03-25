The image object describes the image that is to be rendered.  

* minPixelValue - the minimum stored pixel value in the image
* maxPixelValue - the maximum stored pixel value in the image
* slope - the rescale slope to convert stored pixel values to modality pixel values or 1 if not specified
* intercept - the rescale intercept used to convert stored pixel values to modality values or 0 if not specified 
* windowCenter - the default windowCenter to apply to the image
* windowWidth - the default windowWidth to apply to the image
* rows - number of rows in the image.  This is the same as height but duplicated for convenience
* columns - number of columns in the image.  This is the same as width but duplicated for convenience
* height - the height of the mage.  This is the same as rows but duplicated for convenience
* width - the width of the image.  This is the same as columns but duplicated for convenience
* color - true if pixel data is RGB, false if grayscale
* columnPixelSpacing - horizontal distance between the middle of each pixel (or width of each pixel) in mm or undefined if not known
* rowPixelSpacing - vertical distance between the middle of each pixel (or heigh of each pixel) in mm or undefined if not known

NOTE: It would be nice to remove some of DICOM's complexity here if we can - for example, make all pixel data unsigned, MONOCHROME2 and set pixelPadding to the minimum pixel value (or lower).  This could all be applied on by the ImageLoader plugin to make cornerstone simpler and faster.  If we don't go this route, the following attributes could be added to expose this complexity

* darkToBright - false if image is grayscale and Photometric Interpretation is MONOCHROME1, true otherwise
* bitsAllocated - number of bits allocated per pixel.  
* bitsStored - number of bits stored per pixel
* highBit - the highest bit stored
* pixelRepresentation - 0 unsigned, 1 signed
* pixelPadding - values not to display (always black)

