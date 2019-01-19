## Building GEOS-Chem
First, initialize your build directory. I've clone the GEOS-Chem source code to `~/GC` so I would do
```bash
cmake ~/GC
```

You'll see an error message since you haven't set a run directory. My build directory is `/home/liam/rundirs/geosfp_4x5_standard` so I would do 
```bash
cmake -DRUNDIR=/home/liam/rundirs/geosfp_4x5_standard .
```

Now the build system has been generated and we can build GEOS-Chem like so
```bash
make -j
make install
```