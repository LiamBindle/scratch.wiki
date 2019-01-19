
## Basic usage of "cmake"
The "cmake" executable is used like so
```
cmake [<arguments>] <path to source code | path to build directory>
```

We use variables to set things such as the location of your run directory. Below are the commands for working with variables.

| Action | Command |
| :--- | :--- |
| Setting a variable | `cmake -D<var>=<value> .` |
| Unsetting a variable | `cmake -U<var> .` |

*Note*: The trailing "`.`" in indicates the current directory is the build directory.

Variables are saved in `CMakeCache.txt` which is found in the build directory. This file is generated when `cmake` is run in a new build directory and is updated by all subsequent `cmake` commands.
