```
set(PROJECT_NAME "some_project")
set(PROJECT_VER "1.0.0b")
set(SPIFFS_PARTITION_NAME "spiffs")
set(SPIFFS_PARTITION_DIR "spiffs_data")

set(OUTPUT_NAME "${PROJECT_NAME}_${PROJECT_VER}")

project(${PROJECT_NAME})

spiffs_create_partition_image(${SPIFFS_PARTITION_NAME} ${SPIFFS_PARTITION_DIR} FLASH_IN_PROJECT)

set(spiffs_bin_target "spiffs_${SPIFFS_PARTITION_NAME}_bin")

if(TARGET ${spiffs_bin_target})
    add_custom_target(copy_spiffs_image ALL
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            ${CMAKE_BINARY_DIR}/${SPIFFS_PARTITION_NAME}.bin
            ${CMAKE_BINARY_DIR}/${OUTPUT_NAME}_${SPIFFS_PARTITION_NAME}.bin
        DEPENDS ${spiffs_bin_target}
        COMMENT "Copying SPIFFS image to ${OUTPUT_NAME}_${SPIFFS_PARTITION_NAME}.bin"
    )
endif()
```