The image object describes the image that is to be rendered.  

* minPixelValue - the minimum stored pixel value in the image
* maxPixelValue - the maximum stored pixel value in the image
* slope - the rescale slope to convert stored pixel values to modality pixel values or 1 if not specified
* intercept - the rescale intercept used to convert stored pixel values to modality values or 0 if not specified 
* windowCenter - the default windowCenter to apply to the image
* windowWidth - the default windowWidth to apply to the image
* rows - the number of rows in the image (height)
* columns - the number of columns in the image (width)

The following attributes are part of DICOM and may be included in the future:
* darkToBright - false if image is grayscale and Photometric Interpretation is MONOCHROME1, true otherwise
* bitsAllocated - number of bits allocated per pixel.  
* bitsStored - number of bits stored per pixel
* highBit - the highest bit stored
* pixelRepresentation - 0 unsigned, 1 signed
* pixelPadding - values not to display (always black)

NOTE: We should consider removing some of DICOM's complexity here if we can - for example, make all pixel data unsigned, MONOCHROME2 and set pixelPadding to the minimum pixel value (or lower).  This could all be applied on the server making the client simpler and faster.  Doing this would make the client unable to read WADO images directly though.