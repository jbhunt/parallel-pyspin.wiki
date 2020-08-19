## Streaming video ##

This example demonstrates how to use the `llpyspin.streaming.VideoStream` class to create a video stream for a single camera.
```python
>>> from llpyspin import streaming                                                    
>>> device = 0                                                                        
>>> cap = streaming.VideoStream(device)                                               
INFO : Opening the video stream.
INFO : setting framerate to 30 fps
INFO : setting exposure to 1500 us
INFO : setting binsize to 1 pixel(s)
INFO : setting the ROI parameters to (0, 0, 1080, 1440).
```

The VideoStream class operates almost exactly like OpenCV's [VideoCapture](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html) class.
```Python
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

## Recording video ##

### Creating an instance of a primary camera ###

### Adding one or more secondary camera(s) ###

## Modifying acquisition properties ##