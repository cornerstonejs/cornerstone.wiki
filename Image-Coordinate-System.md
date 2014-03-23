The image coordinate system is used when referring to individual pixels in the image.  The origin of the
coordinate system is such that 0,0 is the top left corner of the top left pixel in the image and columns,rows would be the bottom right corner of the bottom right pixel in the image.  A coordinate of .5,.5 is therefore the center of the top left pixel.

Note that this approach allows simple conversion to the [Pixel Coordinate System](Pixel-Coordinate-System) by using Math.floor().