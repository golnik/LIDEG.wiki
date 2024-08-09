## Requirements

- cmake (build system)
- C++11 compliant compiler
- [boost library](https://www.boost.org/)
- [Eigen library](https://eigen.tuxfamily.org/index.php)
- [cxxopts library](https://github.com/jarro2783/cxxopts)
- [mINI library](https://github.com/metayeti/mINI)
- [SPLINTER library](https://github.com/bgrimstad/splinter)

## Folder structure

After downloading the LIDEG code, it is advised to create the following folder structure required for the compilation:

- LIDEG
  - build
  - cmaketoolchains
  - other folders coming with the LIDEG code (blender, code, etc.)

## CMake toolchain file

One should create a toolchain file where compilers info and paths to all required libraries are specified. The file should be placed in cmaketoolchains folder and have .cmake extension.

Here is an example of the toolchain file:

```
set(CMAKE_FC_COMPILER "gfortran")
set(CMAKE_C_COMPILER "gcc")
set(CMAKE_CXX_COMPILER "g++")

#Boost
set(Boost_INCLUDE_DIR "/opt/ohpc/pub/apps/boost/1.79/include/")
set(Boost_LIB_DIR "/opt/ohpc/pub/apps/boost/1.79/lib/")

set(libs_PATH "/groups/ngolubev/Packages/libs/")

#Eigen
set(Eigen_PATH "${libs_PATH}/Eigen/eigen-3.4.0")

#SPLINTER
set(SPLINTER_INCLUDE_DIR "${libs_PATH}/splinter/include/")
set(SPLINTER_LIB_DIR "${libs_PATH}/splinter/build/")
set(SPLINTER_LIBS "splinter-static-3-0")

#mINI library
set(mINI_INCLUDE_DIR "${libs_PATH}/mINI/src/")

#cxxopts
set(COPTS_INCLUDE_DIR "${libs_PATH}/cxxopts/include/")
```

## Compilation

Navigate to build directory and execute cmake command with the appropriate cmake toolchain script:

`cmake -DCMAKE_TOOLCHAIN_FILE=../cmaketoolchains/file.cmake ../code/`

If cmake is executed successfully you can compile the code with make:

`make -j`