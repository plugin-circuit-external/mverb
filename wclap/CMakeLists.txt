# MVerb as a WCLAP, see docs/dpf.md in circuit-forge
cmake_minimum_required(VERSION 3.25)
project(mverb VERSION 1.0.0 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")

set(SRC "${CMAKE_CURRENT_LIST_DIR}/../plugins/MVerb")
set(CIRCUIT_FORGE_DPF "${CMAKE_CURRENT_LIST_DIR}/../dpf")
include("${CIRCUIT_FORGE}/cmake/circuit-forge-dpf.cmake")

set(BUNDLE "${CMAKE_BINARY_DIR}/mverb.wclap")
if(EMSCRIPTEN)
    add_executable(mverb "${SRC}/DistrhoArtworkMVerb.cpp" "${SRC}/DistrhoUIMVerb.cpp")
    circuit_forge_dpf_editor(mverb BUNDLE "${BUNDLE}" INFO "${SRC}")
else()
    add_executable(mverb "${SRC}/DistrhoPluginMVerb.cpp")
    target_compile_definitions(mverb PRIVATE WCLAP_DPF_VERSION="${PROJECT_VERSION}" WCLAP_DPF_DESCRIPTION="Studio quality reverb")
    circuit_forge_dpf_module(mverb BUNDLE "${BUNDLE}" INFO "${SRC}")
endif()
