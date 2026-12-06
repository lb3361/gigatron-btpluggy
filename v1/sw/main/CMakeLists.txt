set(srcs "main.c"
         "save.c"
         "gap.c"
         "hid.c"
         "hid_parser.c"
         "keyboard.c"
         "gamepad.c"
         "led.c"
         "gigatron.c"
         "nmi.S"
         "pluggy.c" )

idf_component_register(SRCS ${srcs}
                       INCLUDE_DIRS "."
                       REQUIRES esp_hid esp_driver_rmt esp_driver_gpio
                       PRIV_REQUIRES freertos nvs_flash esp_timer spiffs fatfs spi_flash)

# BTM_SetPowerMode (force wide sniff on BR/EDR gamepads) lives in a
# bluedroid-private header.
target_include_directories(${COMPONENT_LIB} PRIVATE
    $ENV{IDF_PATH}/components/bt/host/bluedroid/stack/include
    $ENV{IDF_PATH}/components/bt/host/bluedroid/common/include
    $ENV{IDF_PATH}/components/bt/common/include)
