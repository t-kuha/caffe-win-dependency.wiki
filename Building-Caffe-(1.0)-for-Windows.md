This is an instruction for how to build Caffe (static version) from source. 

### 0. Requirement
- git (For example: https://git-scm.com/download/win)
- CMake (Tested with 3.10.2)
- Visual Studio 2015 (64 bit)
  - This is imperative due to compatibility issue of CUDA compiler & Caffe version
- CUDA (8.0) & cuDNN (6.0) (If you want GPU acceleration)
- Python (As necessary; Tested with Miniconda 3 (64 bit) / Python 3.6.2)


***
### 1. Get source
- Clone Caffe source from official repo:
  ```PowerShell
  $ git clone https://github.com/BVLC/caffe.git
  
  # Check out source for Windows
  $ cd caffe
  $ git checkout windows
  # You can issue "git status" to make sure you're on "windows" branch 
  
  # Go back 
  $ cd ..
  ```

- Download dependency files from my repo:
  ```PowerShell
  # Add --recursive if you also want sources
  $ git clone https://github.com/t-kuha/caffe-win-dependency.git
  ```


***
### 2. Modify Caffe source code

- CMakeLists.txt (~ Line 74)
  ```CMake
  endif()

  if(WIN32)
      add_definitions(/DGOOGLE_GLOG_DLL_DECL=)
  endif()
  
  # ---[ Prebuild dependencies on windows
  #include(cmake/WindowsDownloadPrebuiltDependencies.cmake)
  ```


- cmake/Dependencies.cmake (~ Line 56)

  ```CMake
    find_package(HDF5 COMPONENTS C HL REQUIRED)
    # find_package() lists only file names (not full path)
    link_directories(${HDF5_DIR}/../lib)
    # lib***: Link against static library
    set(HDF5_LIBRARIES libhdf5)
    set(HDF5_HL_LIBRARIES libhdf5_hl)
  else()
  ```


- cmake/Modules/FindLMDB.cmake (~ Line 15)
  ```CMake
  if(MSVC)
    find_path(LMDB_INCLUDE_DIR NAMES  lmdb.h PATHS "${LMDB_DIR}/include")
    find_library(LMDB_LIBRARIES NAMES liblmdb   PATHS "${LMDB_DIR}/lib" )
  else()
  ```


- cmake/Modules/FindLevelDB.cmake (~ Line 8)
  ```CMake
  if(MSVC)
    find_path(LevelDB_INCLUDE NAMES leveldb/db.h
    PATHS ${LEVELDB_ROOT}/include
    DOC "Path in which the file leveldb/db.h is located." )
  
    # Look for the library.
    find_library(LevelDB_LIBRARY NAMES leveldb
      PATHS ${LEVELDB_ROOT}/lib
      DOC "Path to leveldb library." )
  else()
  ```


- cmake/Modules/FindSnappy.cmake (~ Line 10)
  ```CMake
  # if(MSVC)
  #   # rely on snappy-config.cmake
  #   find_package(Snappy NO_MODULE)
  # else()
    find_path(Snappy_INCLUDE_DIR NAMES snappy.h
                                PATHS ${SNAPPY_ROOT_DIR} ${SNAPPY_ROOT_DIR}/include)
  
    find_library(Snappy_LIBRARIES NAMES snappy
                                  PATHS ${SNAPPY_ROOT_DIR} ${SNAPPY_ROOT_DIR}/lib)
  # endif()
  ```

- cmake/Utils.cmake (At the bottom)
  ```CMake
  #-----------------------------------------------------------------------------
  # Option to Build with Static CRT libraries on Windows
  #-------------------------------------------------------------------------------
  MACRO (TARGET_STATIC_CRT_FLAGS)
    if (MSVC AND NOT BUILD_SHARED_LIBS)
      foreach (flag_var
          CMAKE_C_FLAGS CMAKE_C_FLAGS_DEBUG CMAKE_C_FLAGS_RELEASE
          CMAKE_C_FLAGS_MINSIZEREL CMAKE_C_FLAGS_RELWITHDEBINFO
          CMAKE_CXX_FLAGS CMAKE_CXX_FLAGS_DEBUG CMAKE_CXX_FLAGS_RELEASE
          CMAKE_CXX_FLAGS_MINSIZEREL CMAKE_CXX_FLAGS_RELWITHDEBINFO)
        if (${flag_var} MATCHES "/MD")
          string (REGEX REPLACE "/MD" "/MT" ${flag_var} "${${flag_var}}")
        endif (${flag_var} MATCHES "/MD")
      endforeach (flag_var)
  
      set (WIN_COMPILE_FLAGS "")
      # set (WIN_LINK_FLAGS "/NODEFAULTLIB:MSVCRT")
    endif (MSVC AND NOT BUILD_SHARED_LIBS)
  ENDMACRO (TARGET_STATIC_CRT_FLAGS)
  
  #-----------------------------------------------------------------------------
  option (BUILD_STATIC_CRT_LIBS "Build With Static CRT Libraries" OFF)
  if (BUILD_STATIC_CRT_LIBS)
    TARGET_STATIC_CRT_FLAGS ()
  endif (BUILD_STATIC_CRT_LIBS)
  ```


***
### 3. Build

  ```PowerShell
  # Run build command
  $ mkdir _build
  $ cd _build
  $ ..\caffe-win-dependency\build_caffe.cmd <Full path to root dir>/caffe-win-dependency/_install
  ```

***
### 4. Run
#### 4.1 Python
- Copy _<Build directory>/_install/python/caffe_ to _<Python>/Lib/site-packages_

- Check if Caffe works in Python:
```PowerShell
> python -c "import caffe"
```

#### 4.2 Command Line
- Check if command line tool works:
```Power Shell
> _<Build directory>/_install/bin/caffe.exe
caffe.exe: command line brew
usage: caffe <command> <args>

commands:
  train           train or finetune a model
  test            score a model
  device_query    show GPU diagnostic information
  time            benchmark model execution time

  No modules matched: use -help
```