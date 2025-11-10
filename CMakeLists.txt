cmake_minimum_required(VERSION 3.28)

set(CMAKE_SYSTEM_NAME Windows)
set(TOOLCHAIN_PREFIX i686-w64-mingw32)

set(CMAKE_C_COMPILER ${TOOLCHAIN_PREFIX}-gcc)
set(CMAKE_CXX_COMPILER ${TOOLCHAIN_PREFIX}-g++)

# target environment on the build host system
set(CMAKE_FIND_ROOT_PATH /usr/${TOOLCHAIN_PREFIX})

# modify default behavior of FIND_XXX() commands
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

project(titools C CXX)

add_subdirectory(dep/Detours)

set(SDL_STATIC on)
add_subdirectory(dep/SDL3)

add_library(ti_conf STATIC config.cpp config.h)
target_include_directories(ti_conf PUBLIC ./)

add_subdirectory(tgm3_input)
add_subdirectory(tgm3_launcher)
