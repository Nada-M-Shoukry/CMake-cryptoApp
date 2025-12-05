cmake_minimum_required(VERSION 3.10)

set(SOURCES
    ./src/caesar_decrypt.c
    ./src/caesar_encrypt.c
)

add_library(caesar_lib STATIC
    ${SOURCES}
)

target_include_directories(caesar_lib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/inc)
