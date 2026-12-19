# Hi, I'm Patricio 👋

**Electronic engineer focused on embedded systems.** I build devices end to end:
firmware for ESP32 and STM32, the touch UIs that run on them, the PCBs they sit
on, and the Linux services that tie them together.

- 🔧 **Firmware:** C / C++ on ESP32-S3, ESP8266, STM32 and Arduino, with ESP-IDF, FreeRTOS and PlatformIO
- 🖥️ **Embedded UIs:** LVGL on round and 7" RGB touchscreens
- 📡 **Connectivity:** MQTT, ESP-NOW, Wi-Fi, BLE, UART protocols, OTA updates
- 🐧 **Systems:** Python services, Linux (Debian/Ubuntu), systemd, Docker, Home Assistant, GitHub Actions
- 📐 **Hardware:** PCB design in Fusion 360, signal processing (FFT)
- 📍 Chile · 🗣️ Spanish, English

## Featured projects

### 🏠 [homelab](https://github.com/patodelao/homelab): a cloud-free smart home, built end to end
Custom ESP32 firmware, a round touchscreen controller on my desk (the **HomeDeck**,
ESP32-S3 + LVGL), local bridges for Tuya and BLE lights, an agent that makes my
gaming PC part of the house, and a Debian server running Home Assistant and MQTT.
No vendor cloud, zero open ports, config validated in CI. It grew out of an
earlier Raspberry Pi version, esp32_mini_tool.
`ESP-IDF` `LVGL` `MQTT` `ESP-NOW` `Python` `Home Assistant` `Docker`

### 💧 [esp32-water-vending](https://github.com/patodelao/esp32-water-vending): water vending machine with card payments
An ESP32-S3 with a 7" touchscreen that runs a water vending machine. It talks to a card-payment POS over UART with
LRC-checked frames, manages products stored in NVS, handles Wi-Fi setup and a
password-protected admin menu, all in an LVGL interface. Documented with Doxygen.
`ESP-IDF` `FreeRTOS` `LVGL` `UART` `GT911 touch`

### ⌨️ [teclado-mk16](https://github.com/patodelao/teclado-mk16): a 16-key macro keypad that talks to the house
Arduino Uno, a 4×4 diode matrix, an SSD1306 OLED, Bluetooth and IR. The server
sends the key map, the time and the house state; the keypad shows them, receives
and sends IR codes, and even runs Snake and Conway's Game of Life on 2 KB of RAM.
`Arduino` `C++` `Serial protocol` `IR` `Bluetooth`

### 🎸 [elo301_shieldtuner](https://github.com/patodelao/elo301_shieldtuner): a digital tuner shield for STM32
A university project: a custom PCB shield for the NUCLEO-L452RE that samples a
microphone, finds the fundamental frequency with an FFT and shows with LEDs
whether the note is flat, sharp or in tune.
`STM32` `C` `FFT` `PCB design` `Fusion 360`

## Contact

[LinkedIn](https://www.linkedin.com/in/patricio-de-la-o/) · [patricio.delao@sansano.usm.cl](mailto:patricio.delao@sansano.usm.cl)

---

<details>
<summary>🇪🇸 <b>Versión en español</b></summary>

## Hola, soy Patricio 👋

**Ingeniero electrónico enfocado en sistemas embebidos.** Construyo equipos de
punta a punta: firmware para ESP32 y STM32, las interfaces táctiles que corren
en ellos, los PCB donde van montados y los servicios Linux que los conectan.

- 🔧 **Firmware:** C / C++ en ESP32-S3, ESP8266, STM32 y Arduino, con ESP-IDF, FreeRTOS y PlatformIO
- 🖥️ **Interfaces embebidas:** LVGL en pantallas táctiles redondas y RGB de 7"
- 📡 **Conectividad:** MQTT, ESP-NOW, Wi-Fi, BLE, protocolos por UART, actualizaciones OTA
- 🐧 **Sistemas:** servicios en Python, Linux (Debian/Ubuntu), systemd, Docker, Home Assistant, GitHub Actions
- 📐 **Hardware:** diseño de PCB en Fusion 360, procesamiento de señales (FFT)
- 📍 Chile · 🗣️ Español, inglés

## Proyectos destacados

- 🏠 **[homelab](https://github.com/patodelao/homelab):** casa domótica sin nube, hecha de punta a punta. Firmware ESP32 propio, un control táctil redondo en el escritorio (el **HomeDeck**, ESP32-S3 + LVGL), puentes locales para luces Tuya y BLE, un agente que integra el PC a la casa y un servidor Debian con Home Assistant y MQTT. Sin nube de terceros, cero puertos abiertos y configuración validada en CI. Nació de una versión anterior sobre Raspberry Pi, esp32_mini_tool.
- 💧 **[esp32-water-vending](https://github.com/patodelao/esp32-water-vending):** máquina expendedora de agua con pago con tarjeta. ESP32-S3 con pantalla táctil de 7" que habla con un POS por UART (tramas con LRC), guarda productos en NVS y tiene configuración Wi-Fi y menú de administración con clave, todo en LVGL. Documentada con Doxygen.
- ⌨️ **[teclado-mk16](https://github.com/patodelao/teclado-mk16):** teclado de 16 teclas que le habla a la casa. Arduino Uno, matriz 4×4, OLED, Bluetooth e infrarrojo; el servidor le manda el mapa de teclas, la hora y el estado de la casa, y hasta corre Snake y el Juego de la Vida en 2 KB de RAM.
- 🎸 **[elo301_shieldtuner](https://github.com/patodelao/elo301_shieldtuner):** afinador digital en un shield para STM32. Proyecto universitario: PCB propio para la NUCLEO-L452RE que muestrea un micrófono, encuentra la frecuencia fundamental con FFT e indica con LEDs si la nota está baja, alta o afinada.

## Contacto

[LinkedIn](https://www.linkedin.com/in/patricio-de-la-o/) · [patricio.delao@sansano.usm.cl](mailto:patricio.delao@sansano.usm.cl)

</details>
