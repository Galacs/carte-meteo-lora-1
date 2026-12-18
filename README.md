# Carte Meteo Lora 1

*2026-05-19 - 2026-05-30*

Solar and battery powered LoRa weather station

## IC List

- STM32L431CCT6 (Low power MCU)
- HT7150 (+3V3 LDO)
- SX1262TR8 (SX1262 LoRa module)
- WS2812B (Addressable RGB LED)
- MS5607 (Pressure sensor)
- GXHT30 (Humidity and temperature sensor)
- HTU21D (Humidity and temperature sensor)
- BQ25798 (1s battery charger with MPPT)
- TPS6282 (SMPS)

## Related repositories

- [Galacs/weather-client-arduino](https://github.com/Galacs/weather-client-arduino) (weather station firmware)
- [Galacs/weather-server-stack](https://github.com/Galacs/weather-server-stack) (weather server)

## Top preview

![Board top preview](docs/preview_top.png)

## Preview 3d render

![Board 3D preview](docs/preview_iso.png)

![Board bottom preview](docs/preview_bottom.png)

## Pictures

## Pin definitions

```c
#define LORA_RST_PIN PB0
#define LORA_DIO1_PIN PB1
#define LORA_BUSY_PIN PB11
#define LORA_DIO3_PIN PB10
#define LORA_CS_PIN PA4
#define LORA_SCK_PIN PA5
#define LORA_MISO_PIN PA6
#define LORA_MOSI PA7

#define BTN_PIN PB12
#define STATUS_PIN PB13

#define SCL_PIN PB6
#define SDA_PIN PB7
#define CE_PIN PA11
#define INT_PIN PA12
#define QON_PIN PA10

#define RGB_PIN PC13

#define RAIN_PIN PB4
#define W_DIR_PIN PA1
#define WIND_PIN PA0
```
