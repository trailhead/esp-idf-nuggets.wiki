```
set(PROJECT_NAME "some_project")
set(PROJECT_VER "1.0.0b")
set(SPIFFS_PARTITION_NAME "spiffs")
set(SPIFFS_PARTITION_DIR "spiffs_data")

set(OUTPUT_NAME "${PROJECT_NAME}_${PROJECT_VER}")

project(${PROJECT_NAME})

# Custom target to copy ELF, BIN, MAP files to custom filenames after build
add_custom_target(after_gen_project_binary ALL
    DEPENDS gen_project_binary
    COMMAND ${CMAKE_COMMAND} -E copy_if_different ${CMAKE_BINARY_DIR}/${PROJECT_NAME}.elf ${CMAKE_BINARY_DIR}/${OUTPUT_NAME}.elf
    COMMAND ${CMAKE_COMMAND} -E copy_if_different ${CMAKE_BINARY_DIR}/${PROJECT_NAME}.bin ${CMAKE_BINARY_DIR}/${OUTPUT_NAME}.bin
    COMMAND ${CMAKE_COMMAND} -E copy_if_different ${CMAKE_BINARY_DIR}/${PROJECT_NAME}.map ${CMAKE_BINARY_DIR}/${OUTPUT_NAME}.map
)
```
