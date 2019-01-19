# Building GEOS-Chem

### 1. Initialize your build directory

First, initialize your build directory. I've clone the GEOS-Chem source code to `~/GC` so I would do
```bash
cmake ~/GC
```

### 2. Configure your build

You'll see an error message since you haven't set a run directory. My build directory is `/home/liam/rundirs/geosfp_4x5_standard` so I would do 
```bash
cmake -DRUNDIR=/home/liam/rundirs/geosfp_4x5_standard .
```

### 3. Build and install

Now the build system has been generated and we can build GEOS-Chem like so
```bash
make -j
make install
```