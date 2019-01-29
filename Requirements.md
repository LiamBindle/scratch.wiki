**This page has not been completed.**

***

### For GEOS-Chem Classic

1. [CMake](https://cmake.org/download/#latest) (version 3.5 or higher)
2. The updated GEOS-Chem source code ([here](https://github.com/LiamBindle/geos-chem)).

### For GCHP

3. The updated GCHP source code ([here](https://github.com/LiamBindle/gchp)) cloned as a subdirectory of the GEOS-Chem source code.
4. Prebuilt "third-party" libraries for GCHP. These are the `*.a`, `*.mod`, `*.h`, and `*.inc` files for ESMF, MAPL, FVdycore, and Registry from a previous build of GCHP. See below for a more detailed explanation.

#### Prebuilt "third-party" libraries for GCHP
**This is probably the most complicated step, and it's only a temporary workaround**

Currently, the CMake build system is not set up to build ESMF, MAPL, FVdycore, or the registry files because these directories are undergoing major structural changes on other forks. For the time being, we will copy all the important files from their compilation to a directory that CMake can use.

**TODO: explain how to do this.**
