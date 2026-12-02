cmake_minimum_required(VERSION 3.20)
# The version ReShade shows, and the release's (tools/make_release.py).
project(AtmosphereMod VERSION 0.8.0 LANGUAGES C CXX RC)

set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
set(BUILD_CODEC OFF CACHE BOOL "" FORCE)
set(BUILD_PKGCONFIG_FILES OFF CACHE BOOL "" FORCE)
set(BUILD_TESTING OFF CACHE BOOL "" FORCE)
add_subdirectory(${CMAKE_CURRENT_SOURCE_DIR}/../third_party/openjpeg-2.5.3 openjpeg EXCLUDE_FROM_ALL)

set(BZ2_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../third_party/bzip2-1.0.8")
add_library(bz2_static STATIC
    "${BZ2_DIR}/blocksort.c" "${BZ2_DIR}/huffman.c" "${BZ2_DIR}/crctable.c"
    "${BZ2_DIR}/randtable.c" "${BZ2_DIR}/compress.c" "${BZ2_DIR}/decompress.c"
    "${BZ2_DIR}/bzlib.c")
target_include_directories(bz2_static PUBLIC "${BZ2_DIR}")
target_compile_definitions(bz2_static PRIVATE _CRT_SECURE_NO_WARNINGS)

set(AEC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../third_party/libaec-1.1.3")
set(AEC_GEN_INC "${CMAKE_CURRENT_BINARY_DIR}/libaec_gen/include")
file(MAKE_DIRECTORY "${AEC_GEN_INC}")
set(PROJECT_VERSION_MAJOR 1)
set(PROJECT_VERSION_MINOR 1)
set(PROJECT_VERSION_PATCH 3)
set(HAVE_DECL___BUILTIN_CLZLL 0)
set(HAVE_BSR64 1)
set(HAVE_SNPRINTF 1)
configure_file("${AEC_DIR}/cmake/config.h.in" "${AEC_GEN_INC}/config.h")
configure_file("${AEC_DIR}/include/libaec.h.in" "${AEC_GEN_INC}/libaec.h")
add_library(aec_static STATIC
    "${AEC_DIR}/src/decode.c" "${AEC_DIR}/src/encode.c"
    "${AEC_DIR}/src/encode_accessors.c" "${AEC_DIR}/src/vector.c")
target_include_directories(aec_static PUBLIC "${AEC_GEN_INC}" "${AEC_DIR}/include" PRIVATE "${AEC_DIR}/src")

configure_file(src/version.rc.in ${CMAKE_CURRENT_BINARY_DIR}/version.rc @ONLY)
add_library(AtmosphereMod SHARED src/atmosphere_mod.cpp src/weather_feed.cpp src/noaa_gfs.cpp src/dwd_icon.cpp
            src/settings_bridge.cpp src/hotkeys.cpp src/file_dialog.cpp src/perf_report.cpp src/ab_test.cpp
            ${CMAKE_CURRENT_BINARY_DIR}/version.rc)

# The weather feed is an in-process SimConnect client; the SDK's static library
# keeps SimConnect.dll out of the sim's folder.
set(SIMCONNECT_DIR "$ENV{MSFS2024_SDK}/SimConnect SDK")
if(NOT EXISTS "${SIMCONNECT_DIR}/include/SimConnect.h")
    message(FATAL_ERROR "SimConnect SDK not found at ${SIMCONNECT_DIR}; install the MSFS 2024 SDK")
endif()
target_include_directories(AtmosphereMod PRIVATE "${SIMCONNECT_DIR}/include")
target_link_libraries(AtmosphereMod PRIVATE "${SIMCONNECT_DIR}/lib/static/SimConnect.lib" ws2_32 winhttp shlwapi
                      ole32 shell32 uuid  # (ole32, shell32, uuid: the preset import's file dialog)
                      dxgi version        # (the performance report: the GPU, ReShade's version)
                      openjp2 bz2_static aec_static)
target_include_directories(AtmosphereMod PRIVATE
                           ${CMAKE_CURRENT_SOURCE_DIR}/../third_party/reshade/include
                           ${CMAKE_CURRENT_SOURCE_DIR}/../third_party/openjpeg-2.5.3/src/lib/openjp2
                           ${CMAKE_CURRENT_BINARY_DIR}/openjpeg/src/lib/openjp2)
target_compile_features(AtmosphereMod PRIVATE cxx_std_20)
target_compile_definitions(AtmosphereMod PRIVATE NOMINMAX WIN32_LEAN_AND_MEAN UNICODE _UNICODE OPJ_STATIC
                           ATMOSPHEREMOD_VERSION="${PROJECT_VERSION}")
target_compile_options(AtmosphereMod PRIVATE $<$<COMPILE_LANGUAGE:CXX>:/W4 /permissive- /utf-8>)

# ReShade loads add-ons by the .addon64 extension. DLL CRT: the static SimConnect
# library is built against it, and the sim already loads it (its package
# depends on the VC++ runtime), so it adds no dependency.
set_target_properties(AtmosphereMod PROPERTIES
    PREFIX ""
    SUFFIX ".addon64"
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}"
    MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")
