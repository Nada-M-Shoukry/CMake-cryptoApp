cmake_minimum_required(VERSION 3.10)
project(cmake_project)

#set output directories for executables and created libraries
SET(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
SET(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/libs)
SET(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/libs)

#add_subdirectory to import the libraries
#tells CMake to process another CMakeLists.txt file located in a different folder.
add_subdirectory(../Modules/caesar_cipher ${CMAKE_BINARY_DIR}/caesar_build)
add_subdirectory(../Modules/xor_cipher ${CMAKE_BINARY_DIR}/xor_build)

set(APP_SOURCES
    ./app.c
)

add_executable(output ${APP_SOURCES})

#link the executable with the libraries
target_link_libraries(output PRIVATE caesar_lib xor_lib)


target_include_directories(output PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/../Modules/caesar_cipher/inc
    ${CMAKE_CURRENT_SOURCE_DIR}/../Modules/xor_cipher/inc
)
