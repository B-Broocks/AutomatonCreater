cmake_minimum_required(VERSION 3.10)
project(AutomatonCreator)

set(CMAKE_CXX_STANDARD 17)

find_package(CURL REQUIRED)

add_executable(AutomatonCreator main.cpp)

target_link_libraries(AutomatonCreator CURL::libcurl)