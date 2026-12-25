cmake_minimum_required(VERSION 3.20)
project(Echidna LANGUAGES C CXX)

include(FetchContent)

set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)

FetchContent_Declare(
    libhat
    GIT_REPOSITORY https://github.com/BasedInc/libhat.git
    GIT_TAG        d4584e0f31dad34ae4c53d38fadab3213b4c7256
)

FetchContent_Declare(
    minhook
    GIT_REPOSITORY https://github.com/TsudaKageyu/minhook.git
    GIT_TAG        e1a9a8dc1cb777e789fe310bdf11928f86dbc81a
)

FetchContent_Declare(
    imgui
    GIT_REPOSITORY https://github.com/ocornut/imgui.git
    GIT_TAG        dbb5eeaadffb6a3ba6a60de1290312e5802dba5a # v1.91.8
)

FetchContent_MakeAvailable(libhat minhook imgui)

enable_testing()
add_subdirectory(echidna-common)
add_subdirectory(clib-bedsim)
add_subdirectory(echidna-dll)
add_subdirectory(echidna-launcher)
