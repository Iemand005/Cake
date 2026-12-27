cmake_minimum_required(VERSION 3.15)
project(Cake)

include("${CMAKE_CURRENT_SOURCE_DIR}/../FenixEngine/cmake/FenixGame.cmake")

set(FE_EXCLUDE_JOLT ON CACHE BOOL "Disable JOLT" FORCE)

fenix_find_engine()
fenix_collect_imgui_sources(IMGUI_SOURCE_FILES)

fenix_add_game_target(Cake
  WIN32_EXE
  SOURCES main.cpp
  IMGUI_SOURCES ${IMGUI_SOURCE_FILES}
)

fenix_configure_game_target(Cake
  PCH
  PIPEWIRE_X11
)

fenix_copy_resources_post_build(Cake)
# fenix_compile_shaders(Cake DEFINES -DFE_VULKAN TARGET_NAME SPIRV_ShadersCake)

if(MSVC)
  set(USE_STATIC_MSVC_RUNTIME_LIBRARY OFF CACHE BOOL "Use Static MSVC++" FORCE)
  set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL")
  set(KISSFFT_TEST OFF CACHE BOOL "Disable KissFFT tests" FORCE)
  set(KISSFFT_STATIC ON CACHE BOOL "Build static library" FORCE)
endif()

fenix_setup_emscripten(Cake
  RESOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/resources"
)

if(EMSCRIPTEN AND CMAKE_BUILD_TYPE STREQUAL "Release")
  set(CAKE_PAGES_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../FenixWeb/docs/Cake)
  set(CAKE_OUT_DIR $<TARGET_FILE_DIR:Cake>)
  add_custom_command(TARGET Cake POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy ${CAKE_OUT_DIR}/Cake.wasm ${CAKE_PAGES_DIR}/Cake.wasm
    COMMAND ${CMAKE_COMMAND} -E copy ${CAKE_OUT_DIR}/Cake.js ${CAKE_PAGES_DIR}/Cake.js
    COMMAND ${CMAKE_COMMAND} -E copy ${CAKE_OUT_DIR}/Cake.data ${CAKE_PAGES_DIR}/Cake.data
    COMMENT "Publishing CAKE build artifacts to ${CAKE_PAGES_DIR} (Release only)"
  )
endif()
