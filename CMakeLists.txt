cmake_minimum_required(VERSION 3.21)
project(BugTrap LANGUAGES C CXX RC)

if(NOT MSVC OR NOT CMAKE_SIZEOF_VOID_P EQUAL 8)
    message(FATAL_ERROR "BugTrap builds with MSVC for x64 only.")
endif()

option(BUGTRAP_UNICODE "Build the Unicode client (BugTrapU) instead of the multi-byte one (BugTrap)" ON)

# Same CRT as the Visual Studio projects (static), unless the parent project chose one.
if(NOT DEFINED CMAKE_MSVC_RUNTIME_LIBRARY)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

# zlib with minizip, which zips the crash reports.
set(ZLIB_DIR "${CMAKE_CURRENT_SOURCE_DIR}/source/zlib")
set(ZLIB_SOURCES
    adler32.c compress.c crc32.c deflate.c infback.c inffast.c inflate.c inftrees.c
    ioapi.c iowin32.c mztools.c trees.c uncompr.c unzip.c zip.c zutil.c)
list(TRANSFORM ZLIB_SOURCES PREPEND "${ZLIB_DIR}/src/")

add_library(BugTrapZlib STATIC ${ZLIB_SOURCES})
target_include_directories(BugTrapZlib PUBLIC "${ZLIB_DIR}/include")
target_compile_definitions(BugTrapZlib PRIVATE _CRT_NONSTDC_NO_WARNINGS _CRT_SECURE_NO_WARNINGS)

set(CLIENT_DIR "${CMAKE_CURRENT_SOURCE_DIR}/source/Client")
# Native client only. The .NET files (AssemblyInfo, BugTrapNet, NetThunks,
# SymEngineNet) need C++/CLI, which only the Visual Studio solutions build.
set(CLIENT_SOURCES
    BugTrap.cpp BugTrapUI.cpp BugTrapUtils.cpp ColHelper.cpp DescribeErrorDlg.cpp
    Encoding.cpp EnumProcess.cpp FileStream.cpp Globals.cpp HexView.cpp HyperLink.cpp
    ImageView.cpp InMemLogFile.cpp InputStream.cpp LayoutManager.cpp LogFile.cpp
    LogStream.cpp MachineInfoDlg.cpp MachineStateDlg.cpp MainDlg.cpp MemStream.cpp
    ModuleImportTable.cpp OutputStream.cpp PreviewDlg.cpp ResManager.cpp SimpleDlg.cpp
    Splitter.cpp StrHolder.cpp StrStream.cpp SymEngine.cpp TextFormat.cpp TextLogFile.cpp
    TextView.cpp TransferProgressDlg.cpp WaitCursor.cpp XmlLogFile.cpp XmlReader.cpp
    XmlWriter.cpp BugTrap.rc)
list(TRANSFORM CLIENT_SOURCES PREPEND "${CLIENT_DIR}/")

add_library(BugTrap SHARED ${CLIENT_SOURCES})
add_library(BugTrap::BugTrap ALIAS BugTrap)

# Consumers see the public headers only: source/Client also holds internal
# headers with common names (List.h, Array.h, Hash.h, Globals.h...).
foreach(header BugTrap.h BTTrace.h BTAtlWindow.h)
    configure_file("${CLIENT_DIR}/${header}" "${CMAKE_CURRENT_BINARY_DIR}/include/${header}" COPYONLY)
endforeach()
target_include_directories(BugTrap
    PUBLIC "${CMAKE_CURRENT_BINARY_DIR}/include"
    PRIVATE "${CLIENT_DIR}")

# Same names as the Visual Studio outputs: BugTrap[U][D].dll.
if(BUGTRAP_UNICODE)
    target_compile_definitions(BugTrap PRIVATE UNICODE _UNICODE INTERFACE BUGTRAP_UNICODE=1)
    set(output_name BugTrapU)
else()
    target_compile_definitions(BugTrap PRIVATE _MBCS INTERFACE BUGTRAP_UNICODE=0)
    set(output_name BugTrap)
endif()
set_target_properties(BugTrap PROPERTIES
    OUTPUT_NAME "${output_name}"
    OUTPUT_NAME_DEBUG "${output_name}D")

target_compile_definitions(BugTrap PRIVATE BUGTRAP_EXPORTS)
target_compile_options(BugTrap PRIVATE /W4 /GR-)
target_precompile_headers(BugTrap PRIVATE "${CLIENT_DIR}/StdAfx.h")

target_link_libraries(BugTrap PRIVATE BugTrapZlib ws2_32 comctl32 shlwapi version wininet)
# The client checks every `new` against NULL: a crash handler must keep going
# when memory runs out, so operator new returns NULL instead of throwing.
target_link_options(BugTrap PRIVATE nothrownew.obj)
