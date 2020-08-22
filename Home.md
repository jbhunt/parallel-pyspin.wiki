## Project description ##
This package provides another layer of abstraction on top of [PySpin](https://www.flir.com/products/spinnaker-sdk/) (the Python wrapper for FLIR's Spinnaker software development kit). This new layer of abstraction provides these additional features:

1. Parallel operation of cameras via the [multiprocessing](https://docs.python.org/2/library/multiprocessing.html) package.
2. Encapsulation of the procedure for configuring multiple cameras for synchronous video acquisition.

## Operation of multiple cameras in parallel ##
Camera operation is parallelized with the multiprocessing package. Each camera runs on a child process which is forked from the main process. Child processes communicate with the main process via process-safe mechanisms like queues, locks, and shared-memory objects.

## Synchronization of acquisition for multiple cameras ##
USB3 cameras can be configured for synchronous video acquisition using a trigger mechanism. FLIR has provided [instructions](https://www.flir.com/support-center/iis/machine-vision/application-note/configuring-synchronized-capture-with-multiple-cameras) for how to setup the between-camera connectivity required to implement the trigger. There's also a pdf of this documentation [here](https://github.com/jbhunt/parallel-pyspin/blob/master/documentation/configuring-synchronized-capture.pdf) in case that link ever breaks. This package takes care of the software side of the trigger configuration.

## Alternative packages ##
There are several other packages that have similar capabilities and motives. Feel free to check them out and see if they are better suited for your needs:

1. [simple_pyspin](https://github.com/klecknerlab/simple_pyspin)
2. [multi_pyspin](https://github.com/justinblaber/multi_pyspin)

## FLIR USB3 cameras ###
This package was developed using two [Blackfly S USB3](https://www.flir.com/products/blackfly-s-usb3/) cameras, but in theory it should work with any USB3 or GigE camera (i.e., any camera supported by the Spinnaker SDK).
