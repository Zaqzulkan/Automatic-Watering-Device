# Automatic Watering Device

An ESP32 that checks the light, temperature, humidity and soil moisture, then decides if it should turn on the water pump. The readings are shown on an OLED and sent over MQTT. This was my final project for an IoT bootcamp.

![PCB](docs/pcb-top.png)

## Hardware

| Component | Used for | Pin |
|---|---|---|
| DHT11 | Air temperature and humidity | 25 |
| LDR | Light (lux) | 35 |
| Soil moisture sensor | Goes into the pot | 34 |
| HC-SR04 | Water level in the container | 5 (trig), 4 (echo) |
| OLED SSD1306 128x64 | Display | I2C, 0x3C |
| Relay 5V | DC pump | 23 |

## Watering logic

The pump turns on when the light is between 10,000 and 20,000 lux and the temperature is between 24 and 27 C. It stops when soil moisture and air humidity have both reached 60%.

The data goes to the topic `final_project/data/automatic_watering_device` like this:

```json
{"lux": 12000, "dist": 8.5, "soil": 45, "degree": 25.1, "hum": 58}
```

I also tried HTTP to ThingsBoard before this. That code is still there, just commented out.

## PCB

Made with KiCad, files are in `Final_Project_PCB` including the Gerbers. It's a single layer board, all the copper is on the back.

![Copper layer](docs/pcb-copper.png)

## How to use

1. Open `FP_Bootcamp.ino` in Arduino IDE (you need the ESP32 board package).
2. Install Adafruit SSD1306, Adafruit GFX, DHT sensor library and ArduinoJson. `EdspertPubSub` is the MQTT library from the bootcamp.
3. Change the WiFi and MQTT settings to yours.
4. Upload.

## Known bugs

- Soil moisture shows 0% for every reading below 1000, because of an integer division in `SoilMoisture()`.
- If the light or temperature goes out of range while the pump is on, the pump stays on.
- The sensors are read one by one with delays, so the loop is pretty slow.

The notes at the top of the code are in Indonesian, that was my plan before I started writing it.
