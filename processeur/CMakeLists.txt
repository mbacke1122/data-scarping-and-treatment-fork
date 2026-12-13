cmake_minimum_required(VERSION 3.15)
project(ParallelJsonlProcessor CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Enable OpenMP
find_package(OpenMP REQUIRED)

# Download simdjson if not present
if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/simdjson/CMakeLists.txt")
    message(STATUS "Downloading simdjson...")
    execute_process(
        COMMAND git clone --depth 1 --branch v3.6.0 https://github.com/simdjson/simdjson.git
        WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
        RESULT_VARIABLE GIT_RESULT
    )
    if(NOT GIT_RESULT EQUAL 0)
        message(FATAL_ERROR "Failed to clone simdjson. Clone it manually into processeur/simdjson")
    endif()
endif()

# Add simdjson subdirectory
add_subdirectory(simdjson)

# Create executable
add_executable(parallel_jsonl_processor parallel_jsonl_processor.cpp)

# Link dependencies (must come after add_executable)
target_link_libraries(parallel_jsonl_processor PRIVATE simdjson)
if(OpenMP_CXX_FOUND)
    target_link_libraries(parallel_jsonl_processor PRIVATE OpenMP::OpenMP_CXX)
endif()

# Set compiler flags for maximum performance
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU" OR CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    target_compile_options(parallel_jsonl_processor PRIVATE
        -O3
        -march=native
        -Wall
        -Wextra
    )
elseif(MSVC)
    target_compile_options(parallel_jsonl_processor PRIVATE
        /O2
        /arch:AVX2
        /W4
    )
endif()

# Install target
install(TARGETS parallel_jsonl_processor DESTINATION bin)
