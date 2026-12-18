cmake_minimum_required(VERSION 3.4.1)

file(GLOB_RECURSE duktape_SRC
    "*.h"
    "*.c"
    "*.cpp"
)

add_library(duktape SHARED ${duktape_SRC})

# 16 KB ELF segment alignment, required for Android 15+ devices with 16 KB pages
# (NDK r28+ does this by default; needed explicitly with older NDKs).
target_link_libraries(duktape "-Wl,-z,max-page-size=16384")
