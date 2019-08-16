- This is an instruction on how to build static version of boost.

## Configure

```PowerShell
> .\bootstrap.bat
```

## Build
  - Note: Be sure to have correct version of python in the path before building _boost_python_.

```PowerShell
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 ^
runtime-link=static link=static variant=release --with-filesystem
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 ^
runtime-link=static link=static variant=release --with-system
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 ^
runtime-link=static link=static variant=release --with-thread
> .\b2 install -j8 --prefix=<Destination> toolset=msvc address-model=64 ^
runtime-link=static link=static variant=release --with-python
```
