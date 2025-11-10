# SPDX-License-Identifier: MIT
#
# Copyright 2025 Michael Rodriguez
#
# Permission is hereby granted, free of charge, to any person obtaining a copy
# of this software and associated documentation files (the “Software”), to deal
# in the Software without restriction, including without limitation the rights
# to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
# copies of the Software, and to permit persons to whom the Software is
# furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice shall be included in all
# copies or substantial portions of the Software.
#
# THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
# AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
# OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
# SOFTWARE.

# The FATAL_ERROR option is accepted but ignored by CMake 2.6 and higher. It
# should be specified so CMake versions 2.4 and lower fail with an error instead
# of just a warning.
cmake_minimum_required(VERSION 3.22.1 FATAL_ERROR)

project(om26630fdk-playground-ccc
	VERSION 1.0.0.0
	DESCRIPTION "OM26630FDK Playground Command & Control Center"
	HOMEPAGE_URL "https://github.com/mcroddev/om26630fdk-playground-ccc"
	LANGUAGES C CXX)

if (CMAKE_CURRENT_SOURCE_DIR STREQUAL CMAKE_CURRENT_BINARY_DIR)
	message(FATAL_ERROR
		"In-tree builds are forbidden; please create another directory "
		"and rerun CMake from there.")
endif()

# Controls whether or not to use the FOLDER target property to organize targets
# into folders.
#
# Not all CMake generators support recording folder details for targets. The
# Xcode and Visual Studio generators are examples of generators that do.
# Similarly, not all IDEs support presenting targets using folder hierarchies,
# even if the CMake generator used provides the necessary information.
if (CMAKE_VERSION LESS 3.26)
	# CMake versions >=3.26 treat this property as ON by default.
	set_property(GLOBAL PROPERTY USE_FOLDERS ON)
endif()

set(CLANG_VER_MIN "14.0.0")
set(GCC_VER_MIN "11.4.0")

option(OM26630FDK_CCC_WARNINGS_ARE_ERRORS "Treat all warnings as errors" OFF)
option(OM26630FDK_CCC_ENABLE_SANITIZERS "Enable ASan and UBSan if possible" OFF)

# Note that an INTERFACE library is not a "real" library; it does not produce
# artifacts on disk nor does it require source files to be specified; in this
# case it is a way for us to set properties that get inherited by targets when
# they "link" to this library.
add_library(om26630fdk_ccc_build_cfg_base INTERFACE)

# These flags are supported by both clang and gcc and are used regardless of the
# build type and language.
#
# Be sure to verify that this assertion holds when updating the minimum compiler
# versions, as we have no way to automate that process.
set(COMPILER_FLAGS_BASE
	-Wall
	-Walloc-zero
	-Walloca
	-Wcast-qual
	-Wdate-time
	-Wdisabled-optimization
	-Wdouble-promotion
	-Wduplicated-branches
	-Wduplicated-cond
	-Wextra
	-Wfloat-equal
	-Wformat-overflow=2
	-Wformat-signedness
	-Wformat=2
	-Winline
	-Winvalid-pch
	-Wlogical-op
	-Wmissing-declarations
	-Wmissing-include-dirs
	-Wno-aggressive-loop-optimizations
	-Wnull-dereference
	-Wpacked
	-Wredundant-decls
	-Wshadow
	-Wsuggest-attribute=cold
	-Wsuggest-attribute=const
	-Wsuggest-attribute=format
	-Wsuggest-attribute=malloc
	-Wsuggest-attribute=noreturn
	-Wsuggest-attribute=pure
	-Wswitch-default
	-Wswitch-enum
	-Wsync-nand
	-Wtrampolines
	-Wundef
	-Wunknown-pragmas
	-Wunsafe-loop-optimizations
	-Wunused-macros
	-Wvector-operation-performance
	-Wvla
	-std=gnu++17
)

# These flags will apply if and only if gcc is the compiler.
set(COMPILER_FLAGS_BASE_GCC)

if (OM26630FDK_CCC_ENABLE_SANITIZERS)
	list(APPEND COMPILER_FLAGS_BASE -fsanitize=address,undefined)

	target_link_options(
		om26630fdk_ccc_build_cfg_base INTERFACE
		-fsanitize=address,undefined
	)
endif()

set(
	BAD_COMPILER_MSG
	"Your compiler is not supported by this project; please use gcc "
	">=${GCC_VER_MIN} or clang >=${CLANG_VER_MIN}."
)

if (CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
	if (CMAKE_CXX_COMPILER_VERSION LESS ${GCC_VER_MIN})
		message(FATAL_ERROR ${BAD_COMPILER_MSG})
	endif()

	list(APPEND COMPILER_FLAGS_BASE "-ggdb3")
	list(APPEND COMPILER_FLAGS_BASE ${COMPILER_FLAGS_BASE_GCC})
elseif (CMAKE_CXX_COMPILER_ID MATCHES "Clang")
	if (CMAKE_CXX_COMPILER_VERSION LESS ${CLANG_VER_MIN})
		message(FATAL_ERROR ${BAD_COMPILER_MSG})
	endif()

	list(APPEND COMPILER_FLAGS_BASE "-glldb")
else()
	message(FATAL_ERROR "Your compiler is not supported by this project.")
endif()

if (CMAKE_BUILD_TYPE STREQUAL "Debug")
	list(APPEND COMPILER_FLAGS_BASE "-Og")
endif()

target_compile_options(
	om26630fdk_ccc_build_cfg_base INTERFACE
	${COMPILER_FLAGS_BASE}
)

add_subdirectory(src)
