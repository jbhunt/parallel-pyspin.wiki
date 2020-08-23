## Project description ##
This package provides another layer of abstraction on top of [PySpin](https://www.flir.com/products/spinnaker-sdk/) which is the Python wrapper for FLIR's Spinnaker Software Development kit. This new layer of abstraction provides these additional features:

1. parallel operation of cameras via the [multiprocessing](https://docs.python.org/2/library/multiprocessing.html) package
2. encapsulation of the procedure for configuring multiple cameras for synchronous video acquisition

## Operation of multiple cameras in parallel ##
Camera operation is parallelized with the multiprocessing package. Each camera runs on a child process which is forked from the main process. Processes communicate with each other via process-safe mechanisms like queues, locks, and shared-memory objects.

## Synchronization of acquisition for multiple cameras ##
Most of FLIR's machine vision cameras can be configured for synchronous video acquisition using a trigger mechanism. FLIR has provided [instructions](https://www.flir.com/support-center/iis/machine-vision/application-note/configuring-synchronized-capture-with-multiple-cameras) for setting up the between-camera connectivity required to implement the trigger (there's also a pdf of these instructions [here](https://github.com/jbhunt/parallel-pyspin/blob/master/spinnaker/configuring-synchronized-capture.pdf) in case that link ever breaks). This package takes care of the software side of the trigger configuration. One of the cameras is designated the primary camera which is configured to generate a digital signal at the onset of sensor exposure. All secondary cameras use this signal to start their own sensor exposure.

## Similar packages ##
There are several other packages build on top of the Spinnaker SDK that have similar motives. Feel free to check them out and see if they are better suited for your needs.

1. [simple_pyspin](https://github.com/klecknerlab/simple_pyspin)
2. [multi_pyspin](https://github.com/justinblaber/multi_pyspin)

## Supported cameras ###
This package was developed using two [Blackfly S USB3](https://www.flir.com/products/blackfly-s-usb3/) cameras, but in theory it should work for any camera supported by the Spinnaker SDK that can be configured for synchronous acquisition.
