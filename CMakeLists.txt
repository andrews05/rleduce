cmake_minimum_required(VERSION 3.10)

project(rleduce)

set(CMAKE_CXX_STANDARD 17)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++17")

add_subdirectory(Graphite EXCLUDE_FROM_ALL)

add_executable(rleduce src/main.cpp)

target_link_libraries(rleduce Graphite)

target_include_directories(rleduce PUBLIC Graphite)

set_property(TARGET ${PROJECT_NAME}
  PROPERTY
    CXX_STANDARD 17
)
