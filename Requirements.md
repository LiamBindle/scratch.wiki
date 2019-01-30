### Requirements for building GEOS-Chem Classic

1. [CMake](https://cmake.org/download/#latest) (version 3.5 or higher)
2. The updated GEOS-Chem source code ([here](https://github.com/LiamBindle/geos-chem)).

### Requirements for building GCHP

3. The updated GCHP source code ([here](https://github.com/LiamBindle/gchp)) cloned as a subdirectory of the GEOS-Chem source code.
4. Prebuilt "third-party" libraries for GCHP. These are the `*.a`, `*.mod`, `*.h`, and `*.inc` files for ESMF, MAPL, FVdycore, and Registry from a previous build of GCHP. See below for a more detailed explanation.

*** 

#### How to get prebuilt "third-party" libraries for GCHP by scraping a previous GCHP build on your machine
Currently, the CMake build system is not set up to build ESMF, MAPL, FVdycore, or the registry files because these directories are undergoing major structural changes on other forks. For the time being, we will copy all the important files from their compilation to a directory that CMake can use.

The easiest way to obtain these files is to get them from a previous GCHP build. I have been working with GEOS-Chem version 12.0.3, but similar version numbers should be okay. I have written a short script called [scrape_gchp_thirdparty.sh](https://raw.githubusercontent.com/LiamBindle/scratch/master/scrape_gchp_thirdparty.sh) to aid with this. To run it do the following

1. Go to a GCHP subdirectory **which you have already built** (e.g. `~/Code.GCHP.12.0.3`; an official GEOS-Chem release **not my fork**).
   ```
   cd ~/Code.GCHP.12.0.3/GCHP
   ```
2. Run [scrape_gchp_thirdparty.sh](https://raw.githubusercontent.com/LiamBindle/scratch/master/scrape_gchp_thirdparty.sh).
   ```
   wget https://raw.githubusercontent.com/LiamBindle/scratch/master/scrape_gchp_thirdparty.sh
   chmod +x scrape_gchp_thirdparty.sh
   ./scrape_gchp_thirdparty.sh
   ```
   This will create `scraped_gchp_thirdparty.tar.gz` which contains all the `.a`, `.mod`, `.h`, and `.inc` files for ESMF, MAPL, FVdycore, and Registry.
3. Copy and extract `scraped_gchp_thirdparty.tar.gz` to your desired location (e.g. `~/gchp_thirdparty`)
   ```
   cp scraped_gchp_thirdparty.tar.gz ~/gchp_thirdparty
   cd ~/gchp_thirdparty
   tar -xvf scraped_gchp_thirdparty.tar.gz
   ```
   This directory (`~gchp_thirdparty` in this case) is what you should set `THIRD_PARTY` to when building GCHP.
