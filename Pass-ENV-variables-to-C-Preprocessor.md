In root `CMakeLists.txt`:
```
if (DEFINED ENV{CUSTOM_BUILD1})
    message(STATUS "Building Custom Build 1")
    add_compile_definitions(CUSTOM_BUILD1=$ENV{CUSTOM_BUILD1})
else()
     message(FATAL_ERROR "Custom build type not specified in ENV.  Delete the build directory or select Full Clean, then try again.")
endif()
```