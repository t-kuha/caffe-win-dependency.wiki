- This is an instruction on how to build static version of boost.

## Configure

```PowerShell
> .\bootstrap.bat
```

## Compatibility with Python 3.7

- For compatibility with Python3.7, apply [this change](https://github.com/boostorg/python/commit/660487c43fde76f3e64f1cb2e644500da92fe582#diff-467cabb22a6c637452d730accca26d2e)

## Build
  - Note: Be sure to have correct version of python in the path before building _boost_python_.

```PowerShell
> .\b2 install -j8 ^
--prefix=<Destination> toolset=msvc address-model=64 ^
runtime-link=static link=static variant=release ^
--with-filesystem --with-system --with-thread --with-python
```
