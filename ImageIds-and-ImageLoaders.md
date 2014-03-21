A cornerstone imageId is a URL which identifies a single image for cornerstone to display.  The URL scheme in the imageId is used by cornerstone to determine which ImageLoader plugin to call to actually load the image.  This strategy allows cornerstone to simultaneously display multiple images obtained with different protocols from different servers.  For example, cornerstone could display a CT image obtained via WADO along side a dermatology JPEG image stored on a local web server.

Cornerstone does not specify what the contents of the URL are - it is up to the ImageLoader to define the contents of the URL so it can locate the image.  For example, a proprietary ImageLoader plugin could be written to talk to a proprietary server and lookup images using a GUID, filename or database row id.

The live examples use an ImageLoader plugin to server up images for these examples without requiring a server at all.  In this case, the images are base64 encoded and stored in the ImageLoader plugin itself.  The plugin simply converts the base64 pixel data into an array of pixels.

NOTE: It is anticipated that a WADO ImageLoader plugin will be created to allow cornerstone to talk directly to a WADO server.  

Here are some examples of what an imageId would look like for different ImageLoader plugins:

**WADO**

`http://www.medical-webservice.st/RetrieveDocument?requestType=WADO&studyUID=1.2.250.1.59.40211.12345678.678910&seriesUID=1.2.250.1.59.40211.789001276.14556172.67789&objectUID=1.2.250.1.59.40211.2678810.87991027.899772.2&contentType=application%2Fdicom&transferSyntax=1.2.840.10008.1.2.4.50 `

**DICOM CGET**

`dicomcget://pacsarchive:104?studyUid=1.2.250.1.59.40211.12345678.678910&seriesUid=1.2.250.1.59.40211.789001276.14556172.67789&instanceUid=1.2.250.1.59.40211.2678810.87991027.899772.2&frame=0`

**DICOM CMOVE**

`dicomcmove://pacsarchive:104?studyUid=1.2.250.1.59.40211.12345678.678910&seriesUid=1.2.250.1.59.40211.789001276.14556172.67789&instanceUid=1.2.250.1.59.40211.2678810.87991027.899772.2&frame=0`

**Proprietary GUID based**

`custom1://server?imageId=38120cae-bdcd-4102-b799-c8b9965d3421`

**Proprietary database rowid based**

`custom2://server/1353056`

**Proprietary file based**

`custom3://server/dermataologyImages/room10/12345.jpg`

