cmake_minimum_required(VERSION 3.10)

set(SOURCES
    ./src/xor_encrypt.c
    ./src/xor_decrypt.c
)

add_library(xor_lib SHARED ${SOURCES})

target_include_directories(xor_lib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/inc)
