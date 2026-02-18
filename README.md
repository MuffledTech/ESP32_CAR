🚗 ESP32 Bluetooth Controlled Car

A simple 2-wheel Bluetooth controlled car built using an **ESP32** and **L298N motor driver**.
The car is controlled wirelessly through the **BT Car Controller** Android app.

---
## 📖 Overview

This project demonstrates wireless motor control using Bluetooth Classic (SPP) on the ESP32.
The ESP32 receives commands from a mobile app and controls two DC motors via an L298N motor driver.

The car supports:

* Forward / Backward movement
* Left / Right steering
* Stop control
* Adjustable speed

---

## 🧰 Components Required

* ESP32 Dev Module
* L298N Motor Driver
* 2 × DC Motors
* 7.4V Li-ion / LiPo Battery
* Buck Converter (5V output for ESP32)
* Car chassis
* Jumper wires

---

## 💻 Software Required

* Arduino IDE
* ESP32 Board Package
* BluetoothSerial library (included with ESP32 core)
* **BT Car Controller** Android App

---

## 📱 Mobile App Setup

1. Turn ON Bluetooth on your phone.

2. Pair with device name:

   ```
   ESP32_CAR
   ```

3. Open **BT Car Controller** app.

4. Connect to `ESP32_CAR`.

5. Start driving.

---

## 🔌 Connections

### ESP32 → L298N

| L298N | ESP32   |
| ----- | ------- |
| IN1   | GPIO 25 |
| IN2   | GPIO 26 |
| IN3   | GPIO 27 |
| IN4   | GPIO 14 |
| ENA   | GPIO 33 |
| ENB   | GPIO 32 |
| GND   | GND     |

⚠ Remove ENA and ENB jumpers from the L298N board.

---

### 🔋 Power Connections

* Battery + → L298N `+12V`
* Battery – → L298N `GND`
* Battery → Buck Converter → ESP32 `5V`
* Ensure **common ground** between ESP32 and L298N

---

## 🚀 Getting Started

1. Upload the Arduino code to ESP32.
2. Power the system.
3. Connect using the mobile app.
4. Control the car wirelessly.

---

## 📌 Notes

* Make sure all grounds are connected together.
* If ESP32 resets when motors start, add capacitors near the power input.
* L298N has a small voltage drop (~2V), which may reduce motor speed slightly.

---

### 🔧 Future Improvements

* Custom Android control interface
* Battery voltage monitoring
* Obstacle avoidance system
* Upgrade to TB6612FNG motor driver
