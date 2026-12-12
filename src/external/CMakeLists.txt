cmake_minimum_required(VERSION 3.22.1)
set(BUILD_SHARED_LIBS OFF)

if (NOT ZNN_LEGACY AND NOT ANDROID_ABI STREQUAL "riscv64")
    add_library(plthook STATIC
        ${CMAKE_CURRENT_SOURCE_DIR}/plthook/plthook_elf.c
        ${CMAKE_CURRENT_SOURCE_DIR}/plthook/plthook.h
    )
    target_compile_options(plthook PRIVATE -w)
endif ()

