cmake_minimum_required(VERSION 3.15)
project(reverse_engineer_workshop C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(COMMON_SOURCES
    src/main.c)

add_executable(reverse_engineer_workshop ${COMMON_SOURCES})
