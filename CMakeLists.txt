cmake_minimum_required(VERSION 3.16)

project(hospital
        VERSION 1.0.0
        DESCRIPTION "Console-based hospital management system"
        LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB HOSPITAL_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/Code/src/*.cpp")

add_executable(hospital ${HOSPITAL_SOURCES})

target_include_directories(hospital PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/Code/include")

if(MSVC)
    target_compile_options(hospital PRIVATE /W4)
else()
    target_compile_options(hospital PRIVATE -Wall -Wextra -Wshadow)
endif()
