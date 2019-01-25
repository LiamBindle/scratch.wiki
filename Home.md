**Building GEOS-Chem with CMake is still a work in progress.**

This is the current documentation for building GEOS-Chem with CMake. It's sparse because there is still quite a bit to do, but it should be enough to get an overview of the project. This project's forks are https://github.com/LiamBindle/geos-chem and https://github.com/LiamBindle/gchp, and are both **still works in progress**. This scratch project is where I'm putting documentation and project management things for the time being so that the forks contain only essential commits. 

## Project status in brief
GEOS-Chem will build with CMake for `geosfp_4x5_standard/` and `gchp_standard/` run directories using Intel 17.0.5 compilers. The executables run to completion without crashing, but their output *has not* been checked. Other run directories such as `merra2_2x25_tropchem/` build successfully (see [Run Directory Statuses](https://github.com/LiamBindle/scratch/projects/2)) and support for other compilers is implemented (see [Supported Compiler Statuses](https://github.com/LiamBindle/scratch/projects/3)), but the executables have not been checked for runtime errors.

![](https://github.com/LiamBindle/scratch/blob/master/gchp-710.gif?raw=true)

**Note**: The gif above is sped up by ~20x (original build time was ~5 min).


## Current work in brief
Currently, I'm working to get this project to a point where other people can try it to provide feedback and recommend improvements. The last things I need to do before this point are check that GCHP builds and runs with all the major Intel and GCC compiler version, and build the pre-built third-party libraries for GCHP. 


## Links
| | |
|:---|:---|
|**GEOS-Chem fork** | https://github.com/LiamBindle/geos-chem|
|**GCHP fork** | https://github.com/LiamBindle/gchp|
|**Automated GCHP/third-party builds** | https://github.com/LiamBindle/gchp_autobuild |
|**Documentation** | https://github.com/LiamBindle/scratch/wiki|
|**Todo list** | https://github.com/LiamBindle/scratch/projects/1 |
|**Run directories testing statuses** | https://github.com/LiamBindle/scratch/projects/2 |
|**Compiler testing statuses** | https://github.com/LiamBindle/scratch/projects/3 |
