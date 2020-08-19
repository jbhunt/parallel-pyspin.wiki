## Project description ##
This package provides another layer of abstraction on top of [PySpin](https://www.flir.com/products/spinnaker-sdk/) (the Python wrapper for FLIR's Spinnaker software development kit). This new layer of abstraction provides these additional features:

1. Parallel operation of cameras via the [multiprocessing](https://docs.python.org/2/library/multiprocessing.html) package.
2. Encapsulation of the procedure for configuring multiple cameras for synchronous video acquisition.

There are several other packages that have similar capabilities and motives. Feel free to check them out and see if they are better suited for your needs:

1. [simple_pyspin](https://github.com/klecknerlab/simple_pyspin)
2. [multi_pyspin](https://github.com/justinblaber/multi_pyspin)

Finally, this package was developed using two [Blackfly S USB3](https://www.flir.com/products/blackfly-s-usb3/) cameras, but in theory it should work with any USB3 or GigE camera (i.e., any camera supported by the Spinnaker SDK).

## Parallel camera operation ##
Camera operation is parallelized with the multiprocessing package. Each camera runs on its own process which is dynamically spawned and joined with the main process as needed. The child processes make use of the PySpin package to interact with the camera, and they communicate with the main process via process-safe mechanisms like queues.

## Primary and secondary camera synchronization ##
TODO : Provide a description of camera synchronization.
