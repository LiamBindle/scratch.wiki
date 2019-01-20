# Building GEOS-Chem
This is a quickstart guide to building GEOS-Chem Classic and GCHP with CMake. Make sure you have reviewed the [Requirements](https://github.com/LiamBindle/scratch/wiki/Requirements) before continuing with this guide. Some people might find the [Basic usage of "cmake"](https://github.com/LiamBindle/scratch/wiki/CMake-Crash-Course#basic-usage-of-cmake) helpful, but it is not necessary. Descriptions of the directories used in this guide can be found at the [bottom](https://github.com/LiamBindle/scratch/wiki/Quickstart#directories-used-in-this-guide).

## GEOS-Chem Classic
1. Make sure you have satisfied the [Requirements](https://github.com/LiamBindle/scratch/wiki/Requirements).
2. Go to your build directory.
   ```
   cd ~/build-dir
   ```
3. Initialize the build directory. 

   ```
   cmake ~/geos-chem
   ```
   This will return an error message saying the run directory has not been set.

4. Set the run directory (variable name: `RUNDIR`).

   ```
   cmake -DRUNDIR=/home/liam/rundirs/geosfp_4x5_standard .
   ```
   There should be no error messages. At this point, CMake has populated `~/build-dir` with the build file that will compile GEOS-Chem.

5. Build GEOS-Chem.

   ```
   make -j
   ```

6. Install the `geos` executable in your run directory.

   ```
   make install
   ```

## Directories used in this guide

For GEOS-Chem Classic:
| Directory | Description |
| :--- | :--- |
| `~/geos-chem` | The [GEOS-Chem source code](https://github.com/LiamBindle/geos-chem). |
| `~/geos-chem/GCHP` | The [GCHP source code](https://github.com/LiamBindle/gchp). |
| `~/build-dir` | The build directory. This is where CMake saves configuration settings and compiled object files. |
|`~/rundirs/geosfp_4x5_standard` | A normal GEOS-Chem Classic run directory. |
|`~/rundirs/gchp_standard` | A normal GCHP run directory. |
