cmake_minimum_required(VERSION 4.4)
project(task_runner C)

set(CMAKE_C_STANDARD 99)

add_library(core STATIC
        core/core.c)

target_include_directories(core PUBLIC core)

add_executable(scheduler scheduler/main.c scheduler/scheduler.c)
target_link_libraries(scheduler PRIVATE core)

add_executable(runner runner/main.c runner/runner.c)
target_link_libraries(runner PRIVATE core)
