## Streaming video ##
The `llpyspin.streaming.VideoStream` class is provided for streaming video. The main difference between this class and the other classes that handle video acquisition (see below) is that only a single image is kept in the USB device buffer and this image is the most recently acquired image. The other camera classes do not discard images from the buffer until they are written to a video file. This example demonstrates how to create a video stream.
```
>>> from llpyspin import streaming                                                    
>>> device = 0                                                                        
>>> cap = streaming.VideoStream(device)                                               
INFO : opening video stream
```

An instance of the `VideoStream` class possesses most if not all of the same methods as [OpenCV's VideoCapture class](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html). For example, if you'd like to grab an image from the stream, call the object's `read` method which will return the result of the query and the image as a numpy array if the query is successful.
```
>>> cap.isOpened()                                                                    
True
>>> ret,im = cap.read()                                                         
>>> ret                                                                            
True
>>> im                                                                             
array([[2, 2, 1, ..., 1, 1, 1],
       [2, 1, 2, ..., 1, 2, 1],
       [2, 1, 1, ..., 1, 1, 1],
       ...,
       [2, 1, 2, ..., 1, 1, 1],
       [1, 1, 1, ..., 1, 1, 1],
       [1, 1, 1, ..., 1, 1, 1]], dtype=uint8)
```

As with an instance of OpenCV's VideoCapture class be sure to release the stream when you're done.
```
>>> cap.release()                                                                     
INFO : releasing video stream
```
If you'd like to re-open the stream call the `open` method.
```
>>> cap.open()
INFO : opening video stream
```

## Recording video ##
The `llpyspin.primary.PrimaryCamera` and `llpyspin.secondary.SecondaryCamera` classes are provided for creating video recordings (as opposed to streaming video).

### Creating an instance of a primary camera ###
Instead of passing a device index to the constructor, you must provide the camera's serial number (as a string).
```
>>> from llpyspin import primary
>>> device = str(12345678)
>>> cam1 = primary.PrimaryCamera(device)                                                   
INFO : creating primary camera
```

In contrast to a video stream which is either open or closed, a camera is either prepared (or primed) for video recording or not. This state is monitored by the `primed` attribute.
```
>>> cam1.primed                                                                       
False
```

To prime the camera call the `prime` method. This method requires a filename for the video recording as the first positional argument. The filename must be a string and must be suffixed with '.avi' or a `ValueError` will be raised.
```
>>> filename = '<example filename>.avi' # suffixed with .avi
>>> cam1.prime(filename)
INFO : priming primary camera
```

If this all goes well, the camera is now primed for video recording. To start the recording call the `trigger` method.
```
>>> cam1.trigger()
```

To stop the video recording call the `stop` method.
```
>>> cam1.stop()                                                                       
```

### Adding one or more secondary camera(s) ###
The `SecondaryCamera` class is instantiated exactly like the `PrimaryCamera` class.
```
>>> from llpyspin import secondary
>>> device = str(87654321)
>>> cam2 = secondary.SecondaryCamera(device)                                                   
INFO : creating secondary camera
```
The only difference between the two classes is that the secondary camera lacks the `trigger` method.
```
>>> hasattr(cam1,'trigger')
True
>>> hasattr(cam2,'trigger')
False
```

When primed, the secondary camera remains inactive until triggered by the primary camera. You MUST prime the secondary camera before you trigger the primary camera.
```
>>> filename1 = '<example filename>.avi'
>>> cam1.prime(filename1) # prime secondary camera BEFORE the primary camera
>>> filename2 = '<another filename>.avi'
>>> cam2.prime(filename2)
>>> cam1.trigger() # initiates acquisition for both cameras
```

## Modifying acquisition properties ##
All of the classes that handle video acquisition posses modifiable acquisition properties (e.g., framerate). These properties are instances of a [Python Descriptor](https://docs.python.org/3/howto/descriptor.html).
```
>>> cam1.framerate # calls the descriptor's __get__ method
30
>>> cam1.framerate = 60 # calls the descriptor's __set__ method
INFO : setting framerate to 60 fps
```

Acquisition properties are somewhat intelligent. If the value you are attempting to set is outside the range of values the camera supports, the operation will fail.
```
>>> cam1.framerate = 1000000
INFO : failed to set framerate to 1000000 fps
>>> cam1.framerate # the property vale remains unchanged
60
```

If the camera is actively acquiring video, trying to set a property to a new value will raise a `PropertyValueError`.
```
>>> cam1.locked # this attribute monitors a process-safe lock which is acquired during video acquisition
True
>>> cam1.framerate = 10
<traceback>
PropertyValueError : the acquisition lock is engaged
```

Stopping video acquisition releases the video acquisition lock.
```
>>> cam1.stop()
INFO : stopping video acquisition
>>> cam1.locked
False
>>> cam1.framerate = 10
INFO : setting framerate to 10 fps
```

The camera and video stream objects posses four acquisition properties : `framerate`, `exposure`, `binsize`, and `roi`. `framerate` is the acquisition framerate in frames per second. `exposure` is the camera's sensor exposure time in micro seconds. `binsize` is the size of the bin for binning in pixels. `roi` is a tuple which contains the parameters for cropping the video online (i.e., during acquisition). The order of parameters is y-offset, x-offset, height, and width. Increasing the binsize and using a small ROI will increase the maximum framerate you can achieve.