cmake_minimum_required(VERSION 3.16)
project(libiouring_core VERSION 1.0 LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

FetchContent_Declare(
    spdlog
    GIT_REPOSITORY https://github.com/gabime/spdlog.git
    GIT_TAG        v1.15.1
)
FetchContent_MakeAvailable(spdlog)

find_package(PkgConfig REQUIRED)
pkg_check_modules(URING REQUIRED IMPORTED_TARGET liburing)
find_package(Threads REQUIRED)

option(LIBIOURING_CORE_TRACY "Enable Tracy Profiler" OFF)
if(LIBIOURING_CORE_TRACY)
    FetchContent_Declare(
        tracy
        GIT_REPOSITORY https://github.com/wolfpld/tracy.git
        GIT_TAG        v0.13.1
        GIT_SHALLOW    TRUE
    )
    set(TRACY_ENABLE ON CACHE BOOL "" FORCE)
    set(TRACY_ON_DEMAND ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(tracy)
endif()

set(LIBIOURING_CORE_SANITIZER "off" CACHE STRING
    "Sanitizer to enable (tsan|asan|ubsan|asan+ubsan|off)")
if(NOT LIBIOURING_CORE_SANITIZER STREQUAL "off")
    set(SAN_COMMON_FLAGS -fno-omit-frame-pointer -g)

    if(LIBIOURING_CORE_SANITIZER STREQUAL "tsan")
        list(APPEND SAN_COMMON_FLAGS -fsanitize=thread)
    elseif(LIBIOURING_CORE_SANITIZER STREQUAL "asan")
        list(APPEND SAN_COMMON_FLAGS -fsanitize=address)
    elseif(LIBIOURING_CORE_SANITIZER STREQUAL "ubsan")
        list(APPEND SAN_COMMON_FLAGS -fsanitize=undefined)
    elseif(LIBIOURING_CORE_SANITIZER STREQUAL "asan+ubsan")
        list(APPEND SAN_COMMON_FLAGS -fsanitize=address,undefined)
    else()
        message(FATAL_ERROR "Unknown sanitizer: ${LIBIOURING_CORE_SANITIZER}")
    endif()

    add_compile_options(${SAN_COMMON_FLAGS})
    add_link_options(${SAN_COMMON_FLAGS})
endif()

add_library(ServerCore STATIC
    src/ring/RingBuffer.cpp
    src/ring/IoRing.cpp
    src/io/Session.cpp
    src/io/Listener.cpp
    src/job/GlobalQueue.cpp
    src/job/JobQueue.cpp
    src/job/JobTimer.cpp
)

add_library(libiouring_core::ServerCore ALIAS ServerCore)

target_include_directories(ServerCore
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_link_libraries(ServerCore
    PUBLIC
        PkgConfig::URING
        Threads::Threads
    PRIVATE
        spdlog::spdlog
)

if(LIBIOURING_CORE_TRACY)
    target_link_libraries(ServerCore PUBLIC Tracy::TracyClient)
endif()

target_compile_options(ServerCore PRIVATE -Wall -Wextra -Wpedantic)

option(LIBIOURING_CORE_BUILD_TESTS "Build tests" ON)
if(LIBIOURING_CORE_BUILD_TESTS)
    enable_testing()

    FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG        v1.15.0
    )
    FetchContent_MakeAvailable(googletest)

    add_subdirectory(tests)
endif()
