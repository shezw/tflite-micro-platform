project(tflm-platform)
cmake_minimum_required(VERSION 3.13)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(TFLM_PLATFORM_DIR ${CMAKE_CURRENT_SOURCE_DIR})

option(TFLITE_USE_STATIC_MEMORY "Use static memory allocation" OFF)

# signal 
# - micro
# - micro/kernels
# - src
# - src/kiss_fft_wrappers

# tensorflow

# - compiler
# - compiler/mlir
# - compiler/mlir/lite
# - compiler/mlir/lite/core
# - compiler/mlir/lite/core/api
# - compiler/mlir/lite/core/c
# - compiler/mlir/lite/kernels
# - compiler/mlir/lite/kernels/internal
# - compiler/mlir/lite/schemas

# - lite
# - lite/c

# - lite/core
# - lite/core/api
# - lite/core/c

# - lite/kernels
# - lite/kernels/internal
# - lite/kernels/internal/optimized
# - lite/kernels/internal/reference
# - lite/kernels/internal/reference/integer_ops

# - lite/micro
# - lite/micro/arena_allocator
# - lite/micro/kernels
# - lite/micro/memory_planner
# - lite/micro/models
# - lite/micro/testing
# - lite/micro/tflite_bridge

# - lite/schema

# third_party

# - flatbuffers
# - flatbuffers/include

# - gemmlowp
# - gemmlowp/fixedpoint
# - gemmlowp/internal

# - kissfft
# - kissfft/tools

# - ruy
# - ruy/ruy
# - ruy/ruy/profiler

# include directories
include_directories(
    ${TFLM_PLATFORM_DIR}

    ${TFLM_PLATFORM_DIR}/signal
    ${TFLM_PLATFORM_DIR}/signal/micro
    ${TFLM_PLATFORM_DIR}/signal/micro/kernels
    ${TFLM_PLATFORM_DIR}/signal/src
    ${TFLM_PLATFORM_DIR}/signal/src/kiss_fft_wrappers

    ${TFLM_PLATFORM_DIR}/tensorflow
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir/lite
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir/lite/core
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir/lite/core/api
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir/lite/core/c
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir/lite/kernels
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir/lite/kernels/internal
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/mlir/lite/schemas

    ${TFLM_PLATFORM_DIR}/tensorflow/lite
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/c
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/core
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/core/api
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/core/c
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/kernels
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/kernels/internal
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/kernels/internal/optimized
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/kernels/internal/reference
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/kernels/internal/reference/integer_ops
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/micro
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/micro/arena_allocator
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/micro/kernels
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/micro/memory_planner
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/micro/models
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/micro/testing
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/micro/tflite_bridge
    ${TFLM_PLATFORM_DIR}/tensorflow/lite/schema

    ${TFLM_PLATFORM_DIR}/third_party
    ${TFLM_PLATFORM_DIR}/third_party/flatbuffers
    ${TFLM_PLATFORM_DIR}/third_party/flatbuffers/include
    ${TFLM_PLATFORM_DIR}/third_party/gemmlowp
    ${TFLM_PLATFORM_DIR}/third_party/gemmlowp/fixedpoint
    ${TFLM_PLATFORM_DIR}/third_party/gemmlowp/internal
    ${TFLM_PLATFORM_DIR}/third_party/kissfft
    ${TFLM_PLATFORM_DIR}/third_party/kissfft/tools
    ${TFLM_PLATFORM_DIR}/third_party/ruy
    ${TFLM_PLATFORM_DIR}/third_party/ruy/ruy
    ${TFLM_PLATFORM_DIR}/third_party/ruy/ruy/profiler
)

# source files
file(GLOB_RECURSE TFLM_PLATFORM_SRC
    ${TFLM_PLATFORM_DIR}/signal/*.cc

    ${TFLM_PLATFORM_DIR}/tensorflow/lite/*.cc
    ${TFLM_PLATFORM_DIR}/tensorflow/compiler/*.cc

    ${TFLM_PLATFORM_DIR}/third_party/flatbuffers/*.cc
    ${TFLM_PLATFORM_DIR}/third_party/kissfft/*.cc
    ${TFLM_PLATFORM_DIR}/third_party/kissfft/tools/*.c
    ${TFLM_PLATFORM_DIR}/third_party/ruy/ruy/*.cc
)

add_library(tflm-platform STATIC ${TFLM_PLATFORM_SRC})

if(TFLITE_USE_STATIC_MEMORY)
    target_compile_definitions(tflm-platform PRIVATE -DTF_LITE_STATIC_MEMORY)
endif(TFLITE_USE_STATIC_MEMORY)

# examples
# - hello_world
# - hello_world/models

# - micro_speech
# - micro_speech/models
# - micro_speech/testdata

# - person_detection

file(GLOB_RECURSE TFLM_PLATFORM_EXAMPLE_HELLO_WORLD_SRC
    ${TFLM_PLATFORM_DIR}/examples/hello_world/*.cc
)

add_executable(hello_world ${TFLM_PLATFORM_EXAMPLE_HELLO_WORLD_SRC})
target_include_directories(hello_world PRIVATE ${TFLM_PLATFORM_DIR}/examples/hello_world)
target_link_libraries(hello_world tflm-platform)

file(GLOB_RECURSE TFLM_PLATFORM_EXAMPLE_MICRO_SPEECH_SRC
    ${TFLM_PLATFORM_DIR}/examples/micro_speech/*.cc
)
add_executable(micro_speech ${TFLM_PLATFORM_EXAMPLE_MICRO_SPEECH_SRC})
target_include_directories(micro_speech PRIVATE ${TFLM_PLATFORM_DIR}/examples/micro_speech)
target_link_libraries(micro_speech tflm-platform)

file(GLOB_RECURSE TFLM_PLATFORM_EXAMPLE_PERSON_DETECTION_SRC
    ${TFLM_PLATFORM_DIR}/examples/person_detection/*.cc
)
add_executable(person_detection ${TFLM_PLATFORM_EXAMPLE_PERSON_DETECTION_SRC})
target_include_directories(person_detection PRIVATE ${TFLM_PLATFORM_DIR}/examples/person_detection)
target_link_libraries(person_detection tflm-platform)
