cmake_minimum_required(VERSION 3.10.0)
project(LightTracer VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)

# Build GLFW as a subproject (provided in the repo)
add_subdirectory(glfw-master)

# Build Dear ImGui from sources (included in repo)
add_library(imgui STATIC
	imgui-master/imgui.cpp
	imgui-master/imgui_draw.cpp
	imgui-master/imgui_tables.cpp
	imgui-master/imgui_widgets.cpp
	imgui-master/imgui_demo.cpp
	imgui-master/backends/imgui_impl_glfw.cpp
	imgui-master/backends/imgui_impl_opengl3.cpp
)
target_include_directories(imgui PUBLIC
	${CMAKE_SOURCE_DIR}/imgui-master
	${CMAKE_SOURCE_DIR}/imgui-master/backends
)

if (WIN32)
	set(PLATFORM_OPENGL_LIB opengl32)
else()
	find_package(OpenGL REQUIRED)
	set(PLATFORM_OPENGL_LIB ${OPENGL_LIBRARIES})
endif()

target_link_libraries(imgui PUBLIC glfw ${PLATFORM_OPENGL_LIB})

# Main executable and link with imgui, glfw and OpenGL
add_executable(LightTracer main.cpp)
target_link_libraries(LightTracer PRIVATE imgui glfw ${PLATFORM_OPENGL_LIB})