cmake_minimum_required(VERSION 4.0)

find_package(cmake-prelude REQUIRED PATHS node_modules/cmake-prelude)
find_package(cmake-test REQUIRED PATHS node_modules/cmake-test)

project(flattree LANGUAGES C VERSION 0.0.0)

add_library_targets(
  flattree
  HEADERS
    include/flattree.h
  FEATURES
    c_std_99
  SOURCES NONE
)

add_test_subdirectory(test)
