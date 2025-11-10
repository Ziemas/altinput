cmake_minimum_required(VERSION 3.28)

project(detours CXX)

add_library(
  detours STATIC
  src/detours.cpp
  src/modules.cpp
  src/disasm.cpp
  src/image.cpp
  src/creatwth.cpp
  src/disolx86.cpp
  src/disolx64.cpp
  src/disolia64.cpp
  src/disolarm.cpp
  src/disolarm64.cpp
)

target_include_directories(detours PUBLIC src)
target_compile_definitions(detours PRIVATE DETOURS_OPTION_BITS=64)
