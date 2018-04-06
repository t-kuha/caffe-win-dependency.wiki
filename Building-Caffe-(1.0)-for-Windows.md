This is an instruction for how to build Caffe (static version) from source. 

### 0. Requirement
- CMake (Tested with 3.7.2)
- Visual Studio 2017 (64 bit)
- Python (if necessary; Tested with Miniconda 3 (64 bit) / Python 3.6)

***
### 1. Get source
- Clone Caffe source from official repo:
```bash
$ git clone https://github.com/BVLC/caffe.git
$ cd caffe
# Check out source for Windows
$ git checkout windows
```

- Download dependency files from my repo:
```bash
# Add --recursive if you want sources
$ git clone https://github.com/t-kuha/caffe-win-dependency.git
```

### Modify Caffe source code




### Build
```bash
# Set env. variable so that CMake can find HDF5 files
$ set HDF5_ROOT=caffe-win-dependency/_install

# Configure
$
```

### Run
