**This page has not been completed.**

***

### For GEOS-Chem Classic

1. [CMake](https://cmake.org/download/#latest) (version 3.5 or higher)
2. The updated GEOS-Chem source code ([here](https://github.com/LiamBindle/geos-chem)).

### For GCHP

3. The updated GCHP source code ([here](https://github.com/LiamBindle/gchp)) cloned as a subdirectory of the GEOS-Chem source code.
4. Prebuilt "third-party" libraries for GCHP. These are all the `*.a`, `*.mod`, `*.h`, and `*.inc` files that are built when ESMF, MAPL, and FVdycore are compiled. See below for a more detailed explanation.

#### Prebuilt "third-party" libraries for GCHP
Currently, the CMake build system is not set up to build ESMF, MAPL, FVdycore, or the registry files because other forks are working on major structural changes to these directories. For the time being, copy all `*.a`, `*.mod`, `*.h`, and `*.inc` files from a previous GCHP build to some directory which we will point CMake to. The `.a` files should go in `${THIRDPARTY}/lib`, while the `*.mod`, `*.h`, and `*.inc` files should go in `${THIRDPARTY}/include`. 

On my machine I am putting these files in `~/gchp_thirdparty`, so this directory would look like so
```
$ ls -1 ~/gchp_thirdparty
include/
lib/
```
Where `~/gchp_thirdparty/include` has files like `EMSF.h`, `mapl_basemod.mod`, and `ESMF_Conf.inc`, and `~/gchp_thirdparty/lib` has files like `libesmf.a`, `libfvdycore.a`, and `libMAPL_Base.a`.

On my machine I used the following script to copy all these files
```bash
mkdir pkg
mkdir pkg/include
mkdir pkg/lib

find Shared/Linux -type f -name '*.a' | while read lib
do 
	cp $lib pkg/lib
done

find Shared/Linux -type f -name '*.mod' | while read includes
do 
	cp $includes pkg/include
done

find Shared/Linux -type f -name '*.h' | while read includes
do 
	cp $includes pkg/include
done

find Shared/Linux -type f -name '*.inc' | while read includes
do 
	cp $includes pkg/include
done

cp Registry/*.h pkg/include
```