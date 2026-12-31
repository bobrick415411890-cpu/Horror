cmake_minimum_required(VERSION 3.15)
project(HorrorWindows)

set(CMAKE_CXX_STANDARD 17)

add_executable(HorrorWindows HorrorWindows.cpp)

target_link_libraries(HorrorWindows
    user32
    gdi32
    gdiplus
    winmm
    shell32
    winhttp
    advapi32
)