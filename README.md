# Bruce-Firmware-Aether-Board

=====================================================================
 AETHER-BOARD PIN MAP  |  ESP32-S3 N16R8  |  Bruce firmware, ST7796
=====================================================================

[ SPI DEVICES ]  (all five share one bus: SCK 12 / MOSI 11 / MISO 13)

 TFT ST7796 (320x480)
   SCK   -> GPIO 12
   MOSI  -> GPIO 11
   MISO  -> GPIO 13
   CS    -> GPIO 10
   DC    -> GPIO 7
   RST   -> GPIO 4
   BL    -> GPIO 3

 SD Card
   SCK   -> GPIO 12
   MOSI  -> GPIO 11
   MISO  -> GPIO 13
   CS    -> GPIO 14

 CC1101 (sub-GHz radio)
   SCK   -> GPIO 12
   MOSI  -> GPIO 11
   MISO  -> GPIO 13
   CS    -> GPIO 15
   GDO0  -> GPIO 16
   GDO2  -> GPIO 17

 NRF24L01
   SCK   -> GPIO 12
   MOSI  -> GPIO 11
   MISO  -> GPIO 13
   CSN   -> GPIO 18
   CE    -> GPIO 38

 W5500 Ethernet
   SCK   -> GPIO 12
   MOSI  -> GPIO 11
   MISO  -> GPIO 13
   CS    -> GPIO 39
   INT   -> GPIO 40
   RST   -> GPIO 41

[ I2C DEVICES ]

 Touch FT6336U (own I2C bus, address 0x38)
   SDA   -> GPIO 8
   SCL   -> GPIO 9
   RST   -> GPIO 5
   INT   -> GPIO 6

 PN532 RFID (own I2C bus, separate from touch)
   SDA   -> GPIO 47
   SCL   -> GPIO 48

[ DIRECT GPIO ]

 Infrared       TX -> GPIO 1      RX -> GPIO 42
 RF 1-pin       TX -> GPIO 45     RX -> GPIO 46
 GPS / UART     RX -> GPIO 44     TX -> GPIO 43
 BOOT button       -> GPIO 0

=====================================================================
 THINGS TO NOTE
=====================================================================

 1. POWER
    - Every module needs 3.3 V and a common GND with the ESP32-S3.
    - Place a capacitor of 10 uF or more close to the VCC pin of the
      CC1101 and NRF24L01. Without it, these radios often give
      unstable or noisy results.
    - Do not power the CC1101 or NRF24L01 from 5 V.

 2. GPIO 45 AND GPIO 46 (RF 1-pin TX / RX)
    - Both are strapping pins, read by the ESP32-S3 at boot.
    - The RF module must not pull either pin HIGH while the board is
      powering on, or boot can fail or behave unexpectedly.
    - If boot problems appear, disconnect the RF module and power on
      again, then reconnect it after the board has started.

=====================================================================
 NOT USABLE FOR OTHER PURPOSES
 GPIO 26-37 : internal flash / octal PSRAM
 GPIO 19-20 : USB
=====================================================================
Source Code by: Aethers2026
TikTok: AETHERS | @aethers2k26
=====================================================================
