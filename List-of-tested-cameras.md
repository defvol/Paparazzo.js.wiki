### Working with Paparazzo

#### AXIS P1346 Network Camera  

http://plazacam.studentaffairs.duke.edu/mjpg/video.mjpg  

#### Unknown (provided by: @quartarian)

http://195.67.26.73/mjpg/video.mjpg?camera=1

#### Non-IP Cameras

[Motion](http://www.lavrsen.dk/foswiki/bin/view/Motion/WebHome) is a program that monitors the video signal from a wide range of cameras, including simple connected by video capture cards or USB devices.  As well as detecting motion in the video images, it can provide an MJPEG stream on a network socket, thus effectively converting the camera into an IP camera.

Paparazzo can use this [webcam server](http://www.lavrsen.dk/foswiki/bin/view/Motion/MotionGuideBasicFeatures#Webcam_Server) feature of Motion to provide a bandwith-limited video stream from any video camera.

The MJPEG boundaries look like this:

    --BoundaryString
    Content-type: image/jpeg
    Content-Length:       22067
    
    ÿØÿà..JFIF..........ÿÛ.C.
    ...etc.

A small test file is available for [download](http://fbcs.co.uk/wp-content/uploads/motionchunks.dat).

### Couldn't find MJPG path

#### AXIS P1343 Network Camera  

http://96.10.1.168/view/viewer_index.shtml?id=3371540  

### Not tested

AXIS P1344 Network Camera  
http://umevakameran.net.umea.se/view/viewer_index.shtml?id=15461
