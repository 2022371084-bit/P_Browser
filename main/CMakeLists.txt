idf_component_register(
    SRCS "browser.c"
    INCLUDE_DIRS "."
    REQUIRES driver freertos esp_event esp_system mqtt nvs_flash esp-tls esp_wifi esp_netif
)
