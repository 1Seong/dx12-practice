cmake_minimum_required(VERSION 3.21)

project(dx12_practice LANGUAGES CXX)

if(NOT WIN32)
    message(FATAL_ERROR "이 프로젝트는 Windows(D3D12) 전용이다.")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 실행 파일을 build/bin/<Config>/ 에 모은다. 나중에 셰이더·에셋을 옆에 복사하기 쉽다.
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# CI에서 경고를 오류로 다루고 싶을 때: -DDX12_WARNINGS_AS_ERRORS=ON
option(DX12_WARNINGS_AS_ERRORS "Treat compiler warnings as errors" OFF)

add_executable(dx12_practice WIN32
    src/main.cpp
)

target_compile_definitions(dx12_practice PRIVATE
    UNICODE _UNICODE
    WIN32_LEAN_AND_MEAN
    NOMINMAX
)

if(MSVC)
    # /utf-8: 한국어 주석·문자열을 소스와 실행 문자 집합 모두 UTF-8로 처리
    # /permissive-: 표준 준수 모드, /W4: 높은 경고 수준
    target_compile_options(dx12_practice PRIVATE /W4 /permissive- /utf-8 /MP)
    if(DX12_WARNINGS_AS_ERRORS)
        target_compile_options(dx12_practice PRIVATE /WX)
    endif()
    # Visual Studio에서 F5를 눌렀을 때 이 타깃이 시작 프로젝트가 되게 한다.
    set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY VS_STARTUP_PROJECT dx12_practice)
endif()

# D3D12 관련 시스템 라이브러리(Windows SDK에 포함)
# dxcompiler는 셰이더를 런타임에 컴파일하는 2단계에서 추가한다.
target_link_libraries(dx12_practice PRIVATE
    d3d12
    dxgi
    dxguid
)
