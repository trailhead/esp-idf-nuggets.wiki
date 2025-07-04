Remove comment hash to enable, or pass as CLI argument
```
# set(LIST_VARIABLES "yes")
if(DEFINED LIST_VARIABLES)
    message(STATUS "Begin variables list")
    get_cmake_property(_variableNames VARIABLES)
    list (SORT _variableNames)
    foreach (_variableName ${_variableNames})
        message(STATUS "${_variableName}=${${_variableName}}")
    endforeach()
    message(STATUS "End variables list")
endif()
```