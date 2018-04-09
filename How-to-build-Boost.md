This is an instruction on how to build static version of boost.

#### Build

- Configure

```PowerShell
> .\bootstrap.bat
```


- Build
  - Note: _date_time_ is only required for building LevelDB, not for Caffe.
  - Note: Be sure to have correct version of python in the path before building boost_python.

```PowerShell
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 runtime-link=static link=static variant=release --with-filesystem
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 runtime-link=static link=static variant=release --with-system
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 runtime-link=static link=static variant=release --with-thread
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 runtime-link=static link=static variant=release --with-python
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 runtime-link=static link=static variant=release --with-date_time
```