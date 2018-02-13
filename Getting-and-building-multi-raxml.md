# Dependencies

The following dependencies should be installed to get and build multi-raxml:
* python
* MPI
* cmake 2.7 (or newer)
* A C++ compiler supporting C++11 (most of the modern C++ compilers do)

# Compilation
## Linux
Getting the sources:
`git clone git@github.com:BenoitMorel/multi-raxml.git`
Alternatively, you can download and unzip the project from the main page of this github repository.

Compiling:

`mkdir build`

`cd build`

`cmake ..`

`make`

In case compilation fails, check that you have all the required dependencies.


