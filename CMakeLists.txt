cmake_minimum_required(VERSION 3.20)

project(dimeta-tests)

list(
  APPEND
  CMAKE_MODULE_PATH
  ${CMAKE_CURRENT_SOURCE_DIR}/cmake
)

include(config-util)
include(llvm-util)
include(ctest-helper)
include(gpu-detection)

add_subdirectory(support)

option(DITESTS_TYPEART_FILE_SERIALIZATION "Force TypeART FILE (YAML) serialization even on LLVM >= 15" OFF)
set(DITESTS_MUST_EXTRA_ARGS "" CACHE STRING "Extra flags appended to mustrun for miniapp integration tests")

find_package(LLVM CONFIG HINTS "${LLVM_DIR}" REQUIRED)
message(STATUS "Found LLVM ${LLVM_PACKAGE_VERSION} (major=${LLVM_VERSION_MAJOR})")

if(NOT MUST_PATH AND DEFINED ENV{MUST_PATH})
    set(MUST_PATH "$ENV{MUST_PATH}" CACHE PATH "Path to MUST installation")
endif()

find_program(must_run
    NAME mustrun
    PATHS ${MUST_PATH} ${MUST_PATH}/bin ${PROJECT_SOURCE_DIR}/must-dimeta/install/bin
    NO_DEFAULT_PATH
)

find_program(typeart_mpicc
    NAME typeart-mpicc
    PATHS ${MUST_PATH} ${MUST_PATH}/bin ${PROJECT_SOURCE_DIR}/must-dimeta/install/bin
    NO_DEFAULT_PATH
)

find_program(typeart_mpicxx
    NAME typeart-mpic++
    PATHS ${MUST_PATH} ${MUST_PATH}/bin ${PROJECT_SOURCE_DIR}/must-dimeta/install/bin
    NO_DEFAULT_PATH
)

if(NOT must_run OR NOT typeart_mpicc OR NOT typeart_mpicxx)
    message(FATAL_ERROR
        "Could not find required MUST/TypeART executables (must_run=${must_run}, "
        "typeart_mpicc=${typeart_mpicc}, typeart_mpicxx=${typeart_mpicxx}). "
        "Set MUST_PATH via environment variable or -DMUST_PATH=<path>."
    )
endif()

message(STATUS "TypeART mpicc wrapper is set to ${typeart_mpicc}")
message(STATUS "TypeART mpic++ wrapper is set to ${typeart_mpicxx}")
message(STATUS "MUST mustrun is set to ${must_run}")

add_subdirectory(dimeta-verifier-pass)

enable_testing()
add_subdirectory(testsuite)
add_subdirectory(miniapps)
