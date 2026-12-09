<div align="center">

<img src="docs/banner.svg?v=1" alt="Cellular Irrigation - 4G IoT monitoring and pump control" width="100%">

<img src="docs/assets/badges.svg?v=1" alt="Lilygo A7670G, 4G LTE, MQTT, App Inventor, LabVIEW, Arduino, Altium Designer">

</div>

---

<img src="docs/assets/h-overview.svg?v=1" alt="Overview" width="100%">

**Cellular Irrigation** is a remote irrigation system that works over the **4G cellular network**, so it needs no Wi-Fi at the field. Two custom boards measure the plant and its water tank, publish the data through **MQTT**, and let the user turn the **pump** on and off from a phone.

This repository shows the two boards, their firmware and the mobile app **IrrigaTech**.

- **Data board:** air temperature and humidity, soil moisture and battery level.
- **Control board:** water depth, battery voltage and the relay that drives a DC pump.
- **4G LTE connection** on both boards through a Lilygo A7670G module.
- **Mobile app** built with MIT App Inventor: login, live readings and a pump button.
- **LabVIEW HMI** for the PC: live values, charts, a data table and manual pump control.
- **Custom boards** designed in Altium Designer, with the [schematics](schematic) included as PDF.

<img src="docs/assets/h-how.svg?v=1" alt="How it works" width="100%">

<img src="docs/assets/architecture.svg?v=1" alt="Cellular Irrigation architecture, from the sensors to the MQTT broker, the app and LabVIEW" width="100%">

Each board reads its sensors and, every 5 seconds, publishes a JSON message to an MQTT broker through the 4G modem. If the connection drops, the board reconnects by itself.

The app subscribes to both topics and shows the values. When the user presses the pump button, the app publishes `1` or `0` to the control topic, and the control board switches the relay. A LabVIEW HMI on a PC shows the same data in a desktop dashboard (the LabVIEW project is not part of this repository).

<img src="docs/assets/h-hardware.svg?v=1" alt="Hardware" width="100%">

| Block | Data board (Board 01) | Control board (Board 02) |
|---|---|---|
| Module | Lilygo A7670G with ESP32 | Lilygo A7670G with ESP32-S3 |
| Network | 4G LTE, data connection with APN `internet` | 4G LTE, data connection with APN `internet` |
| Sensors | DHT11 (air), capacitive soil sensor, DS3231 RTC | HC-SR04 (water depth), MAX17048 fuel gauge, DS3231 RTC |
| Battery | Resistor divider to read the 18650 cell | 18650 holder and a TP4056 USB-C charger module |
| Output | None | Relay module and a screw terminal for the DC pump (VMOT) |
| Power for the pump | None | Boost converter, with jumpers EN +5V and EN MOT |
| Extra | RGB header | MAX98357A I2S amplifier for a speaker |

<p align="center">
  <img src="docs/photos/boards-overview.jpg?v=1" alt="The data board carrier next to a Lilygo A7670G module, and the assembled control board" width="100%">
</p>

### Data board

The carrier holds the Lilygo module on two rows of pins and has headers for the capacitive sensor, the DHT11 and an RGB output. The soil sensor is read on IO33, the DHT11 on IO25 and the battery divider on IO35. The [schematic](schematic/Board01_DAQ.pdf) is included as a PDF.

<p align="center">
  <img src="docs/photos/board1-3d.jpg?v=1" alt="3D view of the data board" width="38%">
  <img src="docs/photos/board1-pcb.jpg?v=1" alt="Bare data board" width="38%">
</p>

### Control board

The control board carries the Lilygo module with its battery, the relay, the boost converter, the charger, the RTC, the audio amplifier and its own 18650 holder. The silkscreen shows the pin map: TRG IO42, ECH IO39, RLY IO41, SCL IO1, SDA IO21, and LRC IO4, BCLK IO5, DIN IO6 for the audio. The [schematic](schematic/Board02_Control.pdf) is included as a PDF.

<p align="center">
  <img src="docs/photos/board2-assembled.jpg?v=1" alt="Assembled control board" width="32%">
  <img src="docs/photos/board2-3d.jpg?v=1" alt="3D view of the control board" width="32%">
  <img src="docs/photos/board2-pcb.jpg?v=1" alt="Bare control board" width="32%">
</p>

<img src="docs/assets/h-firmware.svg?v=1" alt="Firmware" width="100%">

The firmware is written in Arduino. Each board connects to the 4G network with TinyGSM, then to the MQTT broker with PubSubClient, and publishes one message every 5 seconds. All values are sent as text with two decimals.

| Board | Topic | Direction | Message |
|---|---|---|---|
| Data | `Julian/SM/sensores/pub` | Board to broker | `{"TempAmb","HumAmb","HumSuelo","Battery1"}` |
| Control | `Julian/SM/control/pub` | Board to broker | `{"Battery2","Profundidad","State"}` |
| Control | `Julian/SM/control/sub` | Broker to board | `1` turns the relay on, `0` turns it off |

- `TempAmb` is in °C and `HumAmb` in %. `HumSuelo` is the soil moisture in %, scaled from the 10-bit reading of the capacitive sensor.
- `Battery1` is the charge in %, computed from the cell voltage between 3.0 V and 4.2 V. `Battery2` is the cell voltage in V, read from the MAX17048.
- `Profundidad` is the distance in cm measured by the HC-SR04.
- The relay module is driven active-low, and `State` is the level read on the relay pin, so it reads `0` while the pump is on.

There are four sketches:

- [`code/Cellular_Riego_DataBoard`](code/Cellular_Riego_DataBoard) is the firmware of the data board.
- [`code/Cellular_Riego_MotorBoard`](code/Cellular_Riego_MotorBoard) is the firmware of the control board.
- The two `_Test` sketches read the sensors, the RTC and the battery over the serial port, without the network.

It uses the TinyGSM, PubSubClient, DHT sensor and RTClib libraries. The APN, the broker and the topics are set at the top of each sketch. The firmware holds no credentials.

<img src="docs/assets/h-app.svg?v=1" alt="Mobile app" width="100%">

<p align="center">
  <img src="docs/photos/app-screens.jpg?v=1" alt="IrrigaTech app screens: login, live readings with the pump button, and main menu" width="100%">
</p>

**IrrigaTech** is an Android app made with MIT App Inventor and the Paho MQTT extension.

- **Login:** the user and the password are checked against a Google Sheet, and new users can register.
- **Main menu:** the **Sensores** button opens the live screen.
- **Live screen:** **Conectar** connects to the broker. The app subscribes to both topics and shows the readings of the control board and of the data board. The **Activar Motor** button publishes `1` or `0` to turn the pump on or off.
- The **Cámara** and **Nosotros** buttons are placeholders and return to the main menu.

The [`apk`](apk) folder has the installable `.apk` and the `.aia` source, which can be imported into MIT App Inventor.

<img src="docs/assets/h-labview.svg?v=1" alt="LabVIEW HMI" width="100%">

The **Sistema de Riego IOT** HMI runs on a PC. It was built in LabVIEW and has the same IrrigaTech look as the mobile app. It has five tabs:

- **Login:** user and password, and the battery state of the two devices at the bottom of every screen.
- **Monitoreo:** soil moisture, ambient humidity and ambient temperature, and a **Control del Motor** panel with a manual mode switch for the pump.
- **Graficos:** one live chart per variable and a table with soil moisture, ambient humidity, temperature, time and date.
- **Camara:** water depth in a tank gauge, a video panel and buttons to record, play and send audio.
- **Configuracion:** MQTT connection state of the monitoring and control devices, and a path to save the table with **Descargar Tabla**.

The video panel and the audio buttons are part of the interface design. The firmware published here does not send video or audio yet.

<p align="center">
  <img src="docs/photos/labview-login.jpg?v=1" alt="LabVIEW HMI login screen" width="49%">
  <img src="docs/photos/labview-monitoring.jpg?v=1" alt="LabVIEW HMI monitoring tab with the motor control" width="49%">
</p>

<p align="center">
  <img src="docs/photos/labview-charts.jpg?v=1" alt="LabVIEW HMI charts tab" width="49%">
  <img src="docs/photos/labview-camera.jpg?v=1" alt="LabVIEW HMI camera tab with the tank depth and the audio buttons" width="49%">
</p>

<p align="center">
  <img src="docs/photos/labview-settings.jpg?v=1" alt="LabVIEW HMI settings tab with the MQTT connection state" width="49%">
</p>

<img src="docs/assets/h-status.svg?v=1" alt="Status and next steps" width="100%">

The project is an **experimental prototype**. The boards and the app work together, and the firmware uses a public test broker so it can be tried without any account. That broker has no authentication or encryption, so anyone who knows the topics can read them or send commands.

- Add authentication and TLS to the MQTT connection.
- Give each board its own MQTT client ID.
- Store the readings in the cloud for history and analytics.
- Optimize the power consumption of the nodes.
- Add the camera and the audio features of the HMI, using the audio amplifier of the control board, and complete the Camera and About screens of the app.

<img src="docs/assets/h-structure.svg?v=1" alt="Repository structure" width="100%">

```
docs/
  banner.svg      Banner
  assets/         Section headers, badges and diagram
  photos/         Boards, 3D views, app and HMI screens
apk/
  IrrigaTech_MQTT.apk   Installable app
  IrrigaTech_MQTT.aia   MIT App Inventor project
code/
  Cellular_Riego_DataBoard/        Data board firmware
  Cellular_Riego_DataBoard_Test/   Data board sensor test
  Cellular_Riego_MotorBoard/       Control board firmware
  Cellular_Riego_MotorBoard_Test/  Control board sensor test
schematic/
  Board01_DAQ.pdf      Data board schematic
  Board02_Control.pdf  Control board schematic
```

Intended for educational and research purposes. License to be defined.

Designed and built by **Yafhers Mendoza** for Julian, with his authorization to show it here.

---

<div align="center">

Made by <a href="https://github.com/yafhers"><b>Yafhers Mendoza</b></a> · Electronic Engineer · FPGA · PCB Design · Embedded Systems

</div>
