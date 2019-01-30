This is a quickstart guide to building GEOS-Chem Classic and GCHP with CMake. Make sure you have reviewed the [Requirements](https://github.com/LiamBindle/scratch/wiki/Requirements) before continuing. Some people might find the [Basic usage of "cmake"](https://github.com/LiamBindle/scratch/wiki/Basic-usage-of-%22cmake%22) helpful, but it is not necessary. Descriptions of the directories used in this guide are found at the [bottom](https://github.com/LiamBindle/scratch/wiki/Quickstart#directories-used-in-this-guide).

**Note**: If at any point you want to restart, just delete everything in your build directory (i.e. `rm -rf ~/build-dir/*`).

## Building GEOS-Chem Classic
1. Go to your build directory. See the [FAQ](https://github.com/LiamBindle/scratch/wiki/FAQ#what-is-a-build-directory) if you are not sure what a build-directory is.
   ```
   cd ~/build-dir
   ```
2. Initialize the build directory, telling CMake where the source code is (where you cloned https://github.com/LiamBindle/geos-chem.git). 

   ```
   cmake ~/geos-chem
   ```
   This will return an error message saying the run directory has not been set.

3. Set the run directory (variable name: `RUNDIR`).

   ```
   cmake -DRUNDIR=/home/liam/rundirs/geosfp_4x5_standard .
   ```
   **Note**: The trailing "`.`" tells is important. It tells CMake that the current directory is the build directory.

   At this point, CMake has populated `~/build-dir` with the build files that will compile GEOS-Chem.

4. Build GEOS-Chem.

   ```
   make -j
   ```

5. Install the `geos` executable to your run directory.

   ```
   make install
   ```

***

## Building GCHP

1. Go to your build directory.

   ```
   cd ~/build-dir
   ```
   **Note**: You can reuse `~/build-dir` or make a new one (it doesn't matter).

2. Initialize the build directory (if you haven't already). 

   ```
   cmake ~/geos-chem
   ```

3. Set the run directory.

   ```
   cmake -DRUNDIR=/home/liam/rundirs/gchp_standard .
   ```

4. Set the path to GCHP's third-party libraries. See [Requirements](https://github.com/LiamBindle/scratch/wiki/Requirements) for more information.

   ```
   cmake -DTHIRD_PARTY=/home/liam/gchp_thirdparty .
   ```

5. Build GCHP.

   ```
   make -j
   ```

6. Install the `geos` executable to your run directory.

   ```
   make install
   ```

***

## Directories used in this guide

| Directory | Description |
| :--- | :--- |
| `~/geos-chem` | The [GEOS-Chem source code](https://github.com/LiamBindle/geos-chem). |
| `~/geos-chem/GCHP` | The [GCHP source code](https://github.com/LiamBindle/gchp). |
| `~/build-dir` | The build directory. This is where CMake saves configuration settings and compiled object files. |
|`~/rundirs/geosfp_4x5_standard` | A normal GEOS-Chem Classic run directory. |
|`~/rundirs/gchp_standard` | A normal GCHP run directory. |
|`~/gchp_thirdparty` | The directory where GCHP's third-party libraries are *installed*. It should contain `include/` and `lib/` which have ESMF, MAPL, and FVdycore module files and libraries. <br><br> ~~Pre-built libraries for certain compilers can be downloaded [here](https://github.com/LiamBindle/gchp_autobuild/releases) or built from source with the [GCHP autobuild](https://github.com/LiamBindle/gchp_autobuild) project.~~ (ignore this for now) <br><br> Currently, I'd recommend getting these from a previous GCHP build on your machine (see [Requirements](https://github.com/LiamBindle/scratch/wiki/Requirements#how-to-get-prebuilt-third-party-libraries-for-gchp-by-scraping-a-previous-gchp-build-on-your-machine)). |

