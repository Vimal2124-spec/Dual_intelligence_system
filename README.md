# Battery Motor Controller - VS Code

This project is prepared for **Arduino Uno** using **PlatformIO** in VS Code.

## Folder structure

Battery_Motor_Controller/
├── platformio.ini
└── src/
    └── main.cpp

## How to run

1. Install **VS Code**.
2. Install the **PlatformIO IDE** extension.
3. Open this `Battery_Motor_Controller` folder in VS Code.
4. Connect your Arduino Uno.
5. Select the correct COM port in PlatformIO.
6. Click **Build** (checkmark).
7. Click **Upload** (right arrow).
8. Open Serial Monitor if needed.

## Important

This program controls relays, fans and motors connected to an Arduino. Do not connect motors or batteries directly to Arduino pins. Use an appropriate motor driver, relay module, voltage divider, common ground, and suitable power supply.

The code assumes:
- Arduino Uno
- 16x2 I2C LCD at address 0x27
- LM35 temperature sensor on A2
- A3 is currently represented by a fixed 25°C value
- Motor driver uses IN1-IN4 and ENA/ENB
