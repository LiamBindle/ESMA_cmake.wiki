To load ESMA's macros:
```cmake
cmake_minimum_required (VERSION 3.13)

project (
  GCHP_DEPS
  VERSION 0.0.0
  LANGUAGES Fortran CXX C)

# Make ebcuild's and ESMA's modules available
list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/ESMA_cmake ${CMAKE_CURRENT_SOURCE_DIR}/ecbuild/cmake)

# Load ESMA's macros
include(esma-community)
```

