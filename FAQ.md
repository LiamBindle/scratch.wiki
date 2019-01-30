### What is a build-directory?
**TODO**: explain what this is. 

*Don't use the source code as the build directory.*

### How do I see the compiler commands?
```
make --no-print-directory VERBOSE=1
```

### How do I change compilers?
CMake honours the standard `FC`, `CC`, and `CXX` variables *when the build directory is first initialized*. 

**Note**: If your build directory has already been initialized with a different compiler, you will have to delete it and reinitialize/configure the build directory.

Example:
``` bash
# Delete the current build directory
rm -rf <path to build dir>
mkdir <path to build dir>
cd <path to build dir>
# Set the compiler
export FC=gfortran
export CC=gcc
export CXX=g++
# Initalize the build directory
cmake <path to source-code>
```

### How do I compile for debugging?
This still need to be implemented properly. Currently, you'll just have to set `FC_OPTIONS` manually.

### CMake couldn't find a required package (e.g. NetCDF). What do I do?
**TODO**: Explain adding new search paths.