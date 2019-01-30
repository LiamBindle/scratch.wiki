**Building GEOS-Chem with CMake is still a work in progress.**

This is the current documentation for building GEOS-Chem with CMake. It's pretty sparse but it should be enough for an overview of the project. My forks are https://github.com/LiamBindle/geos-chem and https://github.com/LiamBindle/gchp, and the development branches are `feature/cmake-gchp`. This scratch project is where I'm putting documentation and project management things for the time being so that the forks contain only essential commits. 

## Project status in brief
Currently, GEOS-Chem Classic and GCHP can be built with CMake for certain run directories (see [Run directory statuses](https://github.com/LiamBindle/scratch/projects/2)). I have verified that executables built for `geosfp_4x5_standard/` and `gchp_standard/` run directories run without crashing, but I have not verified their output with a diff test. Support for GCC compilers is implemented but I still need to check the executables for runtime errors (see [Compiler support statuses](https://github.com/LiamBindle/scratch/projects/3)).

![](https://github.com/LiamBindle/scratch/blob/master/gchp-710.gif?raw=true)

**Note**: The gif above is sped up by ~20x (original build time was ~5 min).


## Current work in brief
I'm almost at the point where other people can try building GEOS-Chem with CMake. I still need to double check that GCHP builds with the major GCC and Intel compiler releases and run diff tests. 

#### If you want to try it
If you want to try it out, I'd recommend starting with building GEOS-Chem Classic. GCHP builds the exact same way but requires you set up a directory with ESMF, MAPL, FVdycore, and Registry installation files (`.a`, `.h`, `.mod`, and `.inc` files) in it. This is a temporary measure so that I could make headway on the GCHP build system without waiting for the new MAPL to be merged or the fate of ESMF be determined (as an internal or external dependency). See the [Requirements](https://github.com/LiamBindle/scratch/wiki/Requirements) for more details.

I have designed the new build system to be simple, flexible, and portable, but I have only tried it on a couple machines I have access to. Therefore, **I'm making no guarantees that anything is portable yet.**

That being said, please feel free to email me if you run into problems, or need clarification on how I've set something up. 😄 


## Links
| | |
|:---|:---|
|**GEOS-Chem fork** | https://github.com/LiamBindle/geos-chem|
|**GCHP fork** | https://github.com/LiamBindle/gchp|
|**Documentation** | https://github.com/LiamBindle/scratch/wiki|
|**Todo list** | https://github.com/LiamBindle/scratch/projects/1 |
|**Run directories statuses** | https://github.com/LiamBindle/scratch/projects/2 |
|**Compiler support statuses** | https://github.com/LiamBindle/scratch/projects/3 |
