cmake_minimum_required(VERSION 3.10)

project(RayTracer VERSION 1.0)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

set(SOURCES main.cpp
  src/vec.cpp

)

set(HEADERS
    include/camera.hpp
    include/materials.hpp
    include/vec.hpp
    include/ray.hpp
    include/hitable_list.hpp
    include/sphere.hpp
    include/hitable.hpp)

add_executable(RayTracer ${SOURCES} ${HEADERS})

target_include_directories(RayTracer PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)
