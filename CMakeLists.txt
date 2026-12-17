cmake_minimum_required(VERSION 3.16)

project(ModifiedBTreeAssignment)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(include)

add_executable(ModifiedBTree
    src/main.cpp
    src/btree.cpp
    src/file_manager.cpp
    src/insertion.cpp
    src/deletion.cpp
    src/search.cpp
)
