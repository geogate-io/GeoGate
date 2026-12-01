cmake_minimum_required(VERSION 3.19)

project(geogate
        VERSION 1.0
        LANGUAGES C CXX Fortran)

###############################################################################
### Add module directory 
###############################################################################

list(APPEND CMAKE_MODULE_PATH ${CMAKE_SOURCE_DIR}/cmake)

###############################################################################
### Build options
###############################################################################

option(GEOGATE_USE_CATALYST "Support to Use Catalyst for Insitu Visualization" OFF)
option(GEOGATE_USE_PYTHON   "Support to Interact with Python"                  OFF)
option(GEOGATE_USE_HYDRO    "Support to Ingest Hydrology Data"                 OFF)

###############################################################################
### Set required packages
###############################################################################

# Find MPI
if(NOT MPI_FOUND)
  find_package(MPI REQUIRED)
endif()
add_definitions(${MPI_Fortran_COMPILE_FLAGS})
include_directories(${MPI_Fortran_INCLUDE_PATH})

# Find ESMF
if(NOT ESMF_FOUND)
  find_package(ESMF 8.6.0 REQUIRED)
endif()

# GeoGate's own cmake/FindESMF.cmake (above) creates a plain "esmf" imported
# target, but if ESMF was already found by an ancestor scope (e.g. the
# top-level ufs-weather-model build, which uses find_package(ESMF MODULE)
# and creates the namespaced "ESMF::ESMF" target instead), that block never
# runs and "esmf" is never defined. Alias it once here so every GeoGate
# subdirectory can keep linking against the plain "esmf" name unconditionally.
if(NOT TARGET esmf AND TARGET ESMF::ESMF)
  add_library(esmf ALIAS ESMF::ESMF)
endif()

# Find Catalyst
if(GEOGATE_USE_CATALYST)
  message("ParaView Catalyst plugin is activated.")
  find_package(catalyst 2.0 REQUIRED)
endif()

# Find Conduit
if(GEOGATE_USE_PYTHON)
  message("Python plugin is activated.")
  find_package(Conduit REQUIRED)
endif()

# Find NetCDF-Fortran and ParallelIO (PIO) for the hydro plugin
if(GEOGATE_USE_HYDRO)
  message("Hydro plugin is activated.")

  find_program(NF_CONFIG nf-config REQUIRED)
  execute_process(COMMAND ${NF_CONFIG} --includedir
                   OUTPUT_VARIABLE NETCDF_INCLUDE_DIR
                   OUTPUT_STRIP_TRAILING_WHITESPACE)
  execute_process(COMMAND ${NF_CONFIG} --flibs
                   OUTPUT_VARIABLE NETCDF_FORTRAN_LIBS
                   OUTPUT_STRIP_TRAILING_WHITESPACE)

  if(NOT TARGET PIO::PIO_Fortran)
    find_package(PIO REQUIRED COMPONENTS Fortran)
  endif()
endif()

if(CONDUIT_PYTHON_ENABLED OR CATALYST_USE_PYTHON)
  # Find Python
  set(Python_FIND_STRATEGY "LOCATION")
  find_package(Python COMPONENTS Interpreter Development)
  set(PYTHON_EXECUTABLE "${Python_EXECUTABLE}")
  # Setup Python
  include(cmake/SetupPython.cmake)
  # Conduit requires c++14 support
  set(CMAKE_CXX_STANDARD 14)
  set(CMAKE_CXX_STANDARD_REQUIRED ON)

  message("Python_INCLUDE_DIRS  = ${Python_INCLUDE_DIRS}")
  message("Python_EXECUTABLE    = ${Python_EXECUTABLE}")
  message("Python_EXECUTABLE    = ${PYTHON_EXECUTABLE}")
  message("Python_LIBRARY_DIRS  = ${Python_LIBRARY_DIRS}")
  message("PYTHON_CONFIG_LIBDIR = ${PYTHON_CONFIG_LIBDIR}")
endif()

###############################################################################
### Options for debugging
###############################################################################

if(CMAKE_Fortran_COMPILER_ID MATCHES "GNU")
  set(CMAKE_Fortran_FLAGS "${CMAKE_Fortran_FLAGS} -g -fbacktrace -Waliasing -fcray-pointer -fconvert=big-endian -ffree-line-length-none -fno-range-check -fbacktrace")
  if (DEBUG)
    set(CMAKE_Fortran_FLAGS_DEBUG "${CMAKE_Fortran_FLAGS_DEBUG} -O0 -fno-unsafe-math-optimizations -frounding-math -fsignaling-nans -ffpe-trap=invalid,zero,overflow -fbounds-check")
    set(CMAKE_C_FLAGS_DEBUG "${CMAKE_C_FLAGS_DEBUG} -O0")
  else()
    set(CMAKE_Fortran_FLAGS_RELEASE "-O2")
    set(CMAKE_C_FLAGS_RELEASE "-O2")
  endif()
elseif(CMAKE_Fortran_COMPILER_ID MATCHES "^(Intel)$")
  if(DEBUG)
    set(CMAKE_Fortran_FLAGS_DEBUG "${CMAKE_Fortran_FLAGS_DEBUG} -O0 -check all -check noarg_temp_created -warn -warn noerrors -fp-stack-check -fstack-protector-all -fpe0 -debug -ftrapuv -init=snan,arrays")
    set(CMAKE_C_FLAGS_DEBUG "${CMAKE_C_FLAGS_DEBUG} -O0 -ftrapuv")
  else()
    set(CMAKE_Fortran_FLAGS_RELEASE "-O2 -debug minimal -qoverride-limits")
    set(CMAKE_Fortran_FLAGS_RELEASE "${CMAKE_Fortran_FLAGS_RELEASE} -fp-model consistent")
    set(CMAKE_C_FLAGS_RELEASE       "-O2 -debug minimal")
  endif()
endif()

###############################################################################
### File lists and macros
###############################################################################

list(APPEND geogate_src_files geogate_nuopc.F90)

###############################################################################
### Set variables
###############################################################################

set(CMAKE_Fortran_MODULE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/mod)

###############################################################################
### Application
###############################################################################

add_library(geogate STATIC  ${geogate_src_files})
target_link_libraries(geogate PRIVATE esmf)

# Support for I/O, which is provided by ESMF/NUOPC
add_subdirectory(plugins/io)
add_dependencies(geogate geogate_io)
target_link_libraries(geogate PRIVATE geogate_io)

# Support for hydrology data ingestion (e.g. NWM streamflow via NetCDF/PIO)
add_subdirectory(plugins/hydro)
add_dependencies(geogate geogate_hydro)
target_link_libraries(geogate PRIVATE geogate_hydro)
if(GEOGATE_USE_HYDRO)
  target_include_directories(geogate PUBLIC ${NETCDF_INCLUDE_DIR})
  target_link_libraries(geogate PRIVATE ${NETCDF_FORTRAN_LIBS} PIO::PIO_Fortran)
endif()

# Support for ParaView Catalyst
add_subdirectory(plugins/catalyst)
add_dependencies(geogate geogate_catalyst)
target_link_libraries(geogate PRIVATE geogate_catalyst)
if(GEOGATE_USE_CATALYST)
  target_include_directories(geogate PUBLIC ${CATALYST_PYTHONPATH})
  target_link_libraries(geogate PRIVATE catalyst::catalyst catalyst::catalyst_fortran)
endif()

# Support for Python
add_subdirectory(plugins/python)
add_dependencies(geogate geogate_python)
target_link_libraries(geogate PRIVATE geogate_python)
if(GEOGATE_USE_PYTHON)
  target_include_directories(geogate PUBLIC ${PYTHON_INCLUDE_DIR})
  target_link_libraries(geogate PRIVATE conduit::conduit conduit::conduit_python conduit::conduit_mpi)
  target_link_libraries(geogate PRIVATE ${PYTHON_LIBRARY})
endif()

# Add shared code
add_subdirectory(shared)
add_dependencies(geogate geogate_shared)
target_link_libraries(geogate PRIVATE geogate_shared)
target_include_directories(geogate PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod>)

# List all variables (for debugging)
#get_cmake_property(_variableNames VARIABLES)
#list (SORT _variableNames)
#foreach (_variableName ${_variableNames})
#    if (_variableName MATCHES catalyst OR _variableName MATCHES Catalyst OR _variableName MATCHES CATALYST)
#        message(STATUS "${_variableName}=${${_variableName}}")
#    endif()
#endforeach()

###############################################################################
### Install
###############################################################################

install(
  TARGETS geogate
  EXPORT  geogate-config
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib
  COMPONENT Library)

install(DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/mod DESTINATION ${CMAKE_INSTALL_PREFIX})

install(EXPORT      geogate-config
        DESTINATION lib/cmake )
