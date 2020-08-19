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

### Creating an instance of a primary camera ###

### Adding one or more secondary camera(s) ###

## Modifying acquisition properties ##