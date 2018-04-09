## LMDB


***
## Snappy

- Configure with CMake
  - Set **SNAPPY_BUILD_TESTS=OFF**

- Open Visual Studio solution
  - Change "/MD" -> "/MT" in projects "gflags_static" & "gflags_nothreads_static"

- Build it!


***
## LevelDB
#### Modify CMakeLists.txt

- Comment out the following (lines 6 - 8):
```CMake
# set(Boost_USE_STATIC_LIBS ON)
# set(Boost_USE_MULTITHREAD ON)
# set(Boost_USE_STATIC_RUNTIME OFF)
```

#### Configure by CMake

```PowerShell
> cmake ^
<Path to root of leveldb source> ^
-G"Visual Studio 15 2017 Win64" ^
-DBOOST_ROOT=<Path to where boost is installed> ^
-DBoost_USE_STATIC_LIBS=ON ^
-DBoost_USE_STATIC_RUNTIME=ON ^
-DCMAKE_INSTALL_PREFIX=_install
```

#### Open Visual Studio solution 
- In **"Property Page" -> "C/C++" -> "Code Generation" -> "Runtime Library"**, change **"Multithread DLL /MD"** to **"Multithread /MT"**

- Start build
  - You don't have to build all the projects; only the project "leveldb" will suffice.

#### Installation
- Copy files manualy:
  - Headers: < Build Directory >/Release/leveldb.lib
  - Static library: < Source Directory >/include/leveldb
