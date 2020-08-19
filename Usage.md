## Streaming video ##

This example demonstrates how to use the `llpyspin.streaming.VideoStream` class to create a video stream.
```
>>> from llpyspin import streaming                                                    
>>> device = 0                                                                        
>>> cap = streaming.VideoStream(device)                                               
INFO : Opening the video stream.
```

The VideoStream class operates almost exactly like OpenCV's [VideoCapture](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html) class.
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

As with OpenCV's VideoCapture class be sure to release the stream when you're done.
```
>>> cap.release()                                                                     
INFO : Releasing the video stream.
```

## Recording video ##
The `llpyspin.primary.PrimaryCamera` and `llpyspin.secondary.SecondaryCamera` classes are provided for capturing video recordings (as opposed to streaming video).

### Creating an instance of a primary camera ###
Instead of passing a device index to the constructor, you must provide the camera's serial number (as a string).
```
>>> from llpyspin import primary
>>> device = str(12345678)
>>> cam1 = primary.PrimaryCamera(device)                                                   
INFO : creating primary camera
```

In contrast to a video stream which is either open or closed, a camera is either prepared for video recording or not. This state is monitored by the `primed` attribute.
```
>>> cam1.primed                                                                       
False
```

To primed the camera you call the `prime` method which requires a filename as the first positional argument.
```
>>> filename = '<filename>.avi'
>>> cam1.prime(filename)
INFO : priming primary camera
```

The camera is now ready for video acquisition. To start the recording call the `trigger` method.
```
>>> cam1.trigger()
INFO : triggering primary camera
```

To take stop acquisition call the `stop` method.
```
>>> cam1.stop()                                                                       
INFO : stopping video acquisition
```

One final note : if you need to abort acquisition before you trigger the camera, just call the `stop` method.
```
>>> cam1.prime(filename)
INFO : priming primary camera
>>> cam1.stop()
INFO : stopping video acquisition
```

### Adding one or more secondary camera(s) ###
A secondary camera is created exactly like a primary camera.
```
>>> from llpyspin import secondary
>>> device = str(87654321)
>>> cam2 = secondary.SecondaryCamera(device)                                                   
INFO : creating secondary camera
```
cThe only difference between the two classes is that the secondary camera lacks the `trigger` method.
```
>>> hasattr(cam2,'trigger')
False
```

If you wish to use a secondary camera in conjunction with a primary camera, you MUST prime the secondary camera before you trigger the primary camera.
```
>>> cam1.prime(filename)
INFO : priming primary camera
>>> filename2 = <another filename>.avi
>>> cam2.prime(filename2)
INFO : priming secondary camera
>>> cam1.trigger() # initiates acquisition for both cameras
```

## Modifying acquisition properties ##