cmake_minimum_required(VERSION 3.22)
if(NOT COMMAND idf_component_register)
    message(FATAL_ERROR "This driver is an ESP-IDF component. Run tools/test_library.py for host contract tests.")
endif()
idf_component_register(SRCS 
    INCLUDE_DIRS "." "include" REQUIRES espos_driver_core esp_driver_i2s
    PRIV_REQUIRES esp_timer freertos)
target_compile_features(${COMPONENT_LIB} INTERFACE cxx_std_20)
