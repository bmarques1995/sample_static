cmake_minimum_required(VERSION 3.22)

if(BUILD_FULLY_STATIC)
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -static")
endif()

add_executable(sample sample.cpp)