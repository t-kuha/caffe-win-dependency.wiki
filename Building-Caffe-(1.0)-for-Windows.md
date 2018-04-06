This is an instruction for how to build Caffe (static version) from source. 

### 0. Requirement
- git (For example: https://git-scm.com/download/win)
- CMake (Tested with 3.10.2)
- Visual Studio 2017 (64 bit)
- CUDA (8.0) & cuDNN (5.0) (If you want GPU acceleration)
- Python (As necessary; Tested with Miniconda 3 (64 bit) / Python 3.6)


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


- cmake/Dependencies.cmake (~ Line 7 & 56)
  ```CMake
  # ---[ Boost
  SET(Boost_USE_STATIC_LIBS ON)
  SET(Boost_USE_STATIC_RUNTIME ON)
  ```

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
      set (WIN_LINK_FLAGS "/NODEFAULTLIB:MSVCRT")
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
