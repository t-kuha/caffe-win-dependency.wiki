- Unzip source

- Configure using CMake
  - Set BUILD_SHARED_LIBS=OFF, BUILD_TESTING=OFF, HDF5_BUILD_TOOLS=OFF, HDF5_BUILD_EXAMPLES=OFF

- In project "hdf5-stataic", change "/MD" -> "/MT"

- Build it!