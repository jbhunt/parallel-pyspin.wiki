## Recording video ##
The `llpyspin.primary.PrimaryCamera` and `llpyspin.secondary.SecondaryCamera` classes are provided for creating video recordings (as opposed to streaming video).

### Creating an instance of a primary camera ###
Instead of passing a device index to the constructor, you must provide the camera's serial number (as a string).
```
>>> from llpyspin import primary
>>> device = str(12345678)
>>> cam1 = primary.PrimaryCamera(device)                                                   
```

To prime the camera call the `prime` method. This method requires a filename for the video recording as the first positional argument. The filename must be a string and must be suffixed with '.avi' or '.mp4' or a `ValueError` will be raised.
```
>>> filename = '<example filename>.mp4' # suffixed with .mp4
>>> cam1.prime(filename)
```

If all goes well, the camera is now primed for video recording. To start the recording call the `trigger` method.
```
>>> cam1.trigger()
```

To stop the video recording call the `stop` method. The `stop` method returns a list of timestamps for each frame in the video (in milliseconds).
```
>>> timestamps = cam1.stop()                                                                       
```

### Adding one or more secondary camera(s) ###
The `SecondaryCamera` class is instantiated exactly like the `PrimaryCamera` class.
```
>>> from llpyspin import secondary
>>> device = str(87654321)
>>> cam2 = secondary.SecondaryCamera(device)                                                   
```

The only difference between the two classes is that the secondary camera lacks the `trigger` method.
```
>>> hasattr(cam1,'trigger')
True
>>> hasattr(cam2,'trigger')
False
```

When primed, the secondary camera remains inactive until triggered by the primary camera. You MUST prime the secondary camera before you trigger the primary camera. The `prime` method requires the framerate of the video recording as the second positional argument. If you are using a primary camera to generate the sync signal (as in the examples above), you can simply pass the primary camera's framerate as this argument. If you are using an external signal generator to generate the sync signal, you will need to pass the frequency of this signal in cycles/second instead.
```
>>> filename1 = '<example filename>.mp4'
>>> cam1.prime(filename1) # prime secondary camera BEFORE the primary camera
>>> filename2 = '<another filename>.mp4'
>>> cam2.prime(filename2, cam1.framerate)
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
<traceback>
CameraError: Failed to set framerate
>>> cam1.framerate # the property's value remains unchanged
60
```

If the camera is actively acquiring video, trying to set a property to a new value will raise a `llpyspin.processes.CameraError`.
```
>>> cam1.locked # this attribute monitors a process-safe lock which is acquired during video acquisition
True
>>> cam1.framerate = 10
<traceback>
CameraError : The acquisition lock is engaged
```

Stopping video acquisition releases the video acquisition lock.
```
>>> timestamps = cam1.stop()
>>> cam1.locked
False
>>> cam1.framerate = 10
```

There are four acquisition properties : `framerate`, `exposure`, `binsize`, and `roi`.
1. `framerate` is the acquisition framerate in frames per second.
2. `exposure` is the camera's sensor exposure time in micro seconds.
3. `binsize` is the size of the bin for binning in pixels.
4. `roi` is a tuple which contains the parameters for cropping the video recording online (i.e., during acquisition). The order of parameters is y-offset, x-offset, height, and width.

Increasing the binsize and using a small ROI will increase the maximum framerate you can achieve.