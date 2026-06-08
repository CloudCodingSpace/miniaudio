cmake_minimum_required(VERSION 3.30.0)
cmake_policy(SET CMP0069 NEW)
project(miniaudio)

add_library(miniaudio src.c)
target_include_directories(miniaudio PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include")