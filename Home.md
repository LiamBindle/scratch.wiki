**Building GEOS-Chem with CMake is still a work in progress.**

This is the current documentation for building GEOS-Chem with CMake. It's pretty sparse but it should be enough for an overview of the project. My forks are https://github.com/LiamBindle/geos-chem and https://github.com/LiamBindle/gchp, but keep in mind that these are both **still works in progress**. This scratch project is where I'm putting documentation and project management things for the time being so that the forks contain only essential commits. 

## Project status in brief
Currently, GEOS-Chem will build with CMake for `geosfp_4x5_standard/` and `gchp_standard/` run directories using Intel 17 compilers. The executables run to completion without crashing, but their output *has not* been checked. Other run directories such as `merra2_2x25_tropchem/` build successfully (see [Run directory statuses](https://github.com/LiamBindle/scratch/projects/2)) and support for other compilers is implemented (see [Compiler support statuses](https://github.com/LiamBindle/scratch/projects/3)), but the executables have not been checked for runtime errors.

![](https://github.com/LiamBindle/scratch/blob/master/gchp-710.gif?raw=true)

**Note**: The gif above is sped up by ~20x (original build time was ~5 min).


## Current work in brief
I'm almost at the point where other people can try building GEOS-Chem with CMake. I still need to double check that GCHP builds with the major GCC and Intel compiler releases and run diff tests. 


## Links
| | |
|:---|:---|
|**GEOS-Chem fork** | https://github.com/LiamBindle/geos-chem|
|**GCHP fork** | https://github.com/LiamBindle/gchp|
|**Automated GCHP/third-party builds** | https://github.com/LiamBindle/gchp_autobuild |
|**Documentation** | https://github.com/LiamBindle/scratch/wiki|
|**Todo list** | https://github.com/LiamBindle/scratch/projects/1 |
|**Run directories statuses** | https://github.com/LiamBindle/scratch/projects/2 |
|**Compiler support statuses** | https://github.com/LiamBindle/scratch/projects/3 |
