### 1, Product picture

![ai_camera](ai_camera.webp)

### 2, Product version number

|      | Hardware | Software | Remark |
| ---- | -------- | -------- | ------ |
| 1    | V1.0     | V1.0     | old |
| 2    | V1.1     | V1.1     | latest |

**New Version Update:**
Hardware V1.1 mainly optimizes the antenna, power supply and reset circuits; the GPIO assignments of the LCD, camera, TF card and touch I2C bus stay the same as V1.0, while the LCD / camera / touch reset signals are now controlled by the AW9523 IO expander. Please use the V1.1 example code (`example/V1.1`) for V1.1 boards.

1. Replaced the original PCB onboard antenna with the **ANT1 SMD ceramic antenna** and its matching circuit.
2. Added the feed-forward capacitor **C4** for the **U3** power supply IC.
3. Modified the circuit of the **IC10** IO expander:
   - LCD reset moved from ESP32_EN to IO expander **P0_2**.
   - Camera reset moved from ESP32_EN to IO expander **P0_0**.
   - Added a **10K** pull-up resistor and a **100nF** capacitor on the IO expander reset pin, which is controlled by **ESP_IO12**.
   - Touch screen reset moved from ESP_IO12 to IO expander **P1_4**.
4. Camera LDO power supply (IC1, IC3) changed to **ME6211 2.8V** and **1.8V**.
5. Changed the Q3, Q4, Q8 MOSFETs to **AO3407A**.
6. Changed the value of R56 to **9.1K**.

### 3, product information

- Main Processor IC: ESP32-S3R8 (Xtensa 32-bit LX7 dual-core, up to 240MHz; 8M PSRAM, 16M Flash)
- Camera: GC2145, 2.0 Megapixels, 120-degree wide-angle (compatible with OV2640/OV5640)
- Display: 1.83 inch TFT-LCD capacitive touch screen
- Interface: Type-C (power supply + program burning), 4PIN UART (2mm pitch), 2-pin BAT (SH1.0-2P, 3.7-4.2V, 250mA), I2C expansion pads (SCL/SDA/3V3/GND)
- Size: 56*45*18.6mm
- Material: Acrylic
- Weight: 32g (net weight)

  |                         | [AI Camera Development Board Vision Sensor Board Powered By ESP32](https://www.elecrow.com/ai-camera-development-board-vision-sensor-board-powered-by-esp32.html) |
  | ----------------------- | ------------------------------------------------------------ |
  | Main Chip               | ESP32-S3R8, Xtensa 32-bit LX7 dual-core processor, up to 240MHz |
  | System Memory           | 8M PSRAM, 384KB ROM                                          |
  | Storage                 | 16M Flash                                                    |
  | Wireless Communication  | WiFi 4 (2.4GHz, internal antenna), Bluetooth 5 (internal antenna) |
  | Image Sensor (Camera)   | GC2145, 2.0 Megapixels, 120-degree wide-angle (compatible with OV2640/OV5640) |
  | Screen                  | 1.83 inch (rounded corners) TFT-LCD, capacitive touch, 320*240 |
  | Microphone              | MEMS microphone, sensitivity -26dB±1dB, signal-to-noise ratio 58dB |
  | Speaker                 | 8Ω/1W                                                       |
  | UART Interface          | 4PIN UART serial port connector (pitch 2mm)                  |
  | BAT Interface           | 2-pin battery holder (battery not included) (SH1.0-2P) (3.7-4.2V, 250mA) |
  | Type-C Interface        | Power supply + program burning interface, input power 5V/1A  |
  | Button                  | RESET button, Function button                               |
  | LED Light               | Power indicator, White fill light, RGB Indicator, battery indicator |
  | Power Input             | 5V                                                           |
  | Operating Temperature   | -20~70℃                                                      |
  | Storage Temperature     | -30~80℃                                                      |
  | Dimension               | 56*45*18.6 mm                                                |
  | Shell Material          | Acrylic                                                      |
  | Net Weight              | 32g                                                          |
  | Development Language    | C/C++/MicroPython                                            |
  | Development Environment | ESP-IDF/Arduino/MicroPython                                  |
  | Target Audience         | Students, teachers, makers, industrial vision developers     |
  | Application Scenarios   | Face / object / color / label recognition and tracking, AI voice intercom, smart car vision module, industrial vision classification |

### 4,Quick Start

##### Arduino IDE starts

**Note: For the AI camera, we used ESP32 version 3.2.0. When using Arduino, you must install ESP32 version 3.2.0.**
(Arduino IDE guide: <https://www.elecrow.com/wiki/Get_Started_with_Arduino_IDE.html>)

1.Download the library files used by this product to the 'libraries' folder.

C:\Users\Documents\Arduino\libraries\

For V1.1, the complete set of libraries is already included in the example project: `example/V1.1/AI_Camera_V1.1_Full_Function/AI_Camera-V1.1-Arduino/libraries`.
For V1.0, copy the folders under the `libraries` folder of this repository (`AI_VOX`, `Adafruit_AW9523`, `Adafruit_BusIO`, `ArduinoJson`, `ESP32-audioI2S-master`, `LovyanGFX`, `UrlEncode`, `lvgl` and `lv_conf.h`).

2.Open the Arduino IDE

3.Open the example code:
- V1.1: `example/V1.1/AI_Camera_V1.1_Full_Function/AI_Camera-V1.1-Arduino/AI_Camera-V1.1-Arduino.ino`
- V1.0: `example/V1.0/AICamera_demo/` (`Blink_LED`, `Camera_TFCard`, `HTTP_Recogition`, `RGB_Light`, `Screen`, `SquareLine_Lvgl`, `mic_speaker`)

4.Open the code configuration environment (Tools menu), set the parameters as below and burn it.

| Item                 | Value                              |
| -------------------- | ---------------------------------- |
| Board                | ESP32S3 Dev Module                 |
| ESP32 Arduino        | 3.2.0                              |
| Flash Size           | 16MB (128Mb)                       |
| Flash Mode           | QIO                                |
| PSRAM                | OPI PSRAM                          |
| Partition Scheme     | elecrow_s3 (10MB APP with OTA)     |
| USB CDC On Boot      | Disabled (default)                 |
| Upload Speed         | 921600                             |

5.Select the correct port number and click "Upload". If no port appears after connecting the board, please install the USB-to-serial driver: <https://www.elecrow.com/download/custom/CH341SER.zip>

##### Factory firmware flashing (optional)

The precompiled factory firmware and the flash download tool (ESP32-S3) are in the `factory_firmware` folder; the detailed steps are in `factory_firmware/readme.md`.

1.Select the chip **ESP32-S3** and choose the firmware files.
2.Enter the address:

boot_app0.bin--------------------0xe000
xxxx.ino.bin---------------------0x10000
xxxx.ino.bootloader.bin----------0x0
xxxx.ino.partitions.bin----------0x8000

3.Select the correct port number and click "Start". After the download is complete, press the RESET button to show the demo.

![flash03](factory_firmware/flash03.jpg)

### 5,Folder structure.

|--3D file: 3D STEP model of the AI Camera board (`000_ai_camera_module_esp32-all_asm-20260116.stp`).

|--Eagle_SCH&PCB: Contains **Eagle CAD** schematic (`.sch`) and PCB layout (`.brd`) files for each hardware version (V1.0 and V1.1). These are used for circuit design and PCB manufacturing.

|--example: Provides example code and projects to demonstrate how to use the hardware and libraries. `V1.0` contains the module demos (`AICamera_demo`) and `V1.1` contains the full-function project (`AI_Camera_V1.1_Full_Function`). These examples help users get started quickly.

|--factory_firmware: Precompiled factory firmware (`.bin`), the flash download tool and the firmware flashing guide (`readme.md`).

|--factory_sourcecode: Arduino source code of the factory firmware (`AI_Camera-V1.1-Arduino`).

|--libraries: Libraries required by the examples (LVGL, LovyanGFX, Adafruit_AW9523, Adafruit_BusIO, ArduinoJson, ESP32-audioI2S, AI_VOX, UrlEncode and `lv_conf.h`).

### 6,Pin definition

![ai_camera_pinout](ai_camera_pinout.webp)

**Expansion interface**

| Interface | Pins | Connect to |
| --------- | ---- | ---------- |
| UART (J5, 4-pin, pitch 2mm) | GND, VCC, RX, TX | VCC is 5V from USB VBUS; RX = ESP32-S3 GPIO44 (U0RXD), TX = ESP32-S3 GPIO43 (U0TXD), via Q1/Q2 level shifters |
| I2C expansion pads | SCL, SDA, 3V3, GND | SCL = GPIO15, SDA = GPIO16 (shared with the touch panel and the AW9523 IO expander) |
| BAT (J3, SH1.0-2P) | +, - | 3.7-4.2V, 250mA |

**ESP32-S3 GPIO assignment (V1.1)**

| Function | Signal | GPIO |
| -------- | ------ | ---- |
| LCD (ST7789, SPI) | DC / CS / SCK / MOSI | 9 / 10 / 14 / 13 |
| LCD reset | via IO expander | AW9523 P0_2 (V1.0: ESP32_EN) |
| Touch (CST816S, I2C, address 0x15) | SCL / SDA / INT / RST | 15 / 16 / 11 / AW9523 P1_4 (V1.0: GPIO12) |
| IO expander (AW9523, I2C) | SCL / SDA / RST | 15 / 16 / 12 |
| TF card (SPI, shared with LCD) | MISO / SCK / MOSI | 6 / 7 / 8 |
| Camera (DVP) | XCLK / SIOC(SCL) / SIOD(SDA) | 39 / 40 / 41 |
| Camera (DVP) | D0 / D1 / D2 / D3 / D4 / D5 / D6 / D7 | 20 / 18 / 17 / 19 / 21 / 47 / 38 / 46 |
| Camera (DVP) | VSYNC / HREF / PCLK | 42 / 45 / 48 |
| Camera reset | via IO expander | AW9523 P0_0 (V1.0: ESP32_EN) |

Note: the pin definitions above follow `src/AICamera_V1.h` and `src/GFX/LovyanGFX_Driver.h` of the V1.1 example project.
