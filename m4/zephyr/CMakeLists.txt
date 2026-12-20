# Copyright 2026 by Frobenius Norm LLC 2026-12-16
# The M4 Lisp: the package's src/, linked against the M4's own liblamblisp.a.
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(lamblisp_m4)
file(GLOB LL_SRC ${CMAKE_CURRENT_SOURCE_DIR}/../../src/*.cpp ${CMAKE_CURRENT_SOURCE_DIR}/../../src/*.c)
target_sources(app PRIVATE ${LL_SRC})
target_link_libraries(app PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/../liblamblisp.a)
