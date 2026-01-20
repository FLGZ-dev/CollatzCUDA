cmake_minimum_required(VERSION 3.18)
project(Collatz4 LANGUAGES CXX CUDA)

# Compiler standards
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CUDA_STANDARD 14)

# Enable position independent code for linking into MPI runtimes, etc.
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Try to find MPI (optional). If you want MPI required, change REQUIRED.
find_package(MPI)
if(MPI_FOUND)
  message(STATUS "MPI found: ${MPI_CXX_COMPILE_FLAGS} ${MPI_CXX_LINK_FLAGS}")
endif()

# Collect sources (adjust pattern if you have more sources)
set(SRC_FILES
  ${CMAKE_CURRENT_SOURCE_DIR}/Collatz4.cu
)

add_executable(Collatz4 ${SRC_FILES})

# Make the `Common` headers available to the target (contains .cuh files)
target_include_directories(Collatz4 PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/Common)

# CUDA target properties
set_target_properties(Collatz4 PROPERTIES
  CUDA_SEPARABLE_COMPILATION ON
  POSITION_INDEPENDENT_CODE ON
)

# Recommended NVCC flags: adjust for your GPU archs
target_compile_options(Collatz4 PRIVATE
  $<$<COMPILE_LANGUAGE:CUDA>:--expt-relaxed-constexpr>
)

# Link MPI if available
if(MPI_FOUND)
  target_include_directories(Collatz4 PRIVATE ${MPI_CXX_INCLUDE_PATH})
  target_link_libraries(Collatz4 PRIVATE MPI::MPI_C)
endif()

# Install target (optional)
install(TARGETS Collatz4 RUNTIME DESTINATION bin)

# Usage hint for users
message(STATUS "To build: mkdir -p build && cd build && cmake .. && make -j");
message(STATUS "If you need MPI, configure and build with an MPI-aware compiler (e.g. mpicxx) or ensure MPI is discoverable to CMake.")
