# Automatic Watering Device

I kept forgetting to water a plant, so I built a computer for it. An ESP32 measures the light, the air, the soil and the water tank, shows it all on a small screen, sends it out over MQTT and switches a pump when the moment is right.

Is this easier than a cup of water? No. But a cup has no MQTT.

![Component side of the PCB](docs/pcb-top.png)

## What it measures

| Part | Measures | Pin |
|---|---|---|
| DHT11 | Air temperature and humidity | GPIO 25 |
| LDR | Light in lux | GPIO 35 |
| Soil moisture sensor | How thirsty the plant is | GPIO 34 |
| HC-SR04 | Distance to the water in the tank | GPIO 5 (trigger), GPIO 4 (echo) |
| SSD1306 OLED, 128x64 | Nothing, it just shows the numbers | I2C, address 0x3C |
| 5 V relay | Switches the DC pump | GPIO 23 |

## When it waters

The pump starts with 10,000 to 20,000 lux and 24 to 27 degrees Celsius, which is a nice morning. While those hold, it stops as soon as soil and air are both at 60% or more.

Every round of the loop also publishes one JSON message:

```json
{"lux": 12000, "dist": 8.5, "soil": 45, "degree": 25.1, "hum": 58}
```

Topic: `final_project/data/automatic_watering_device`

There is an older version in the comments that posted to ThingsBoard over HTTPS. MQTT won.

## Hardware

The PCB is in `Final_Project_PCB`, made in KiCad, with the Gerber files next to it. It started with two layers and ended with one, and a single layer board is something you can make at home without crying.

![Copper side of the PCB](docs/pcb-copper.png)

## Build it

1. Open `FP_Bootcamp.ino` in the Arduino IDE with ESP32 support.
2. Install Adafruit SSD1306, Adafruit GFX, DHT sensor library and ArduinoJson. `EdspertPubSub` is a small MQTT wrapper from the course where this project began.
3. Fill in your own Wi-Fi and your own MQTT broker.
4. Upload it and add water. To the tank, not to the board.

## Known issues

- `SoilMoisture()` divides two integers before it multiplies, so everything below 1000 becomes 0%. The plant looks a lot more dramatic than it is.
- The pump keeps its last state when the light or the temperature leaves the window. It should switch off there.
- The sensors are read one after the other with delays, and twice per loop. A timer would be kinder.
