In cornerstone, a tool is what makes an image interactive.  A few examples of common tools and their purpose:

1. Window Width / Window Center Adjustment.  Mainly used with grayscale images to view a subset of the images dynamic range (e.g. focus on the lung tissue in a CT or the bones in a CT).  
2. Length measurement.  Determine how the length of a structure in the image
3. Region of interest.  Calculate the mean, standard deviation and area of a set of pixels in the image (e.g. ellipse, rectangle or freehand)
4. Zoom.  Zoom in the image to better see the detail in the image.
5. Pan. View different parts of the image - typically done while zooming.  Often done with the mouse wheel 
6. Scroll.  Changing to a the next or previous image in a series.  Often done with the mouse wheel.

Due the wide variety of types of images, user preferences, input mechanisms and functionality, you will find a variety of interaction paradigms used for tools.  Aware of this challenge, cornerstone was intentionally designed to be flexible such that any type of interaction paradigm could be realized on top of cornerstone.  The cornerstone tools library is therefore optional and is even packaged as a separate file so it can be omitted entirely if needed.  