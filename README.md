# Smart Shoe – IoT Safety and Step Monitoring System

## Overview
Smart Shoe is an IoT-based wearable system designed to improve user safety and track physical activity.  
It uses motion sensors and distance detection to count steps, detect obstacles, and send alerts via Telegram.

The system is built using an ESP32 microcontroller, accelerometer, ultrasonic sensor, and WiFi connectivity.

---

## Features
- Real-time step counting using accelerometer
- Obstacle detection using ultrasonic sensor
- Telegram alert notifications
- LED and buzzer safety indicators
- WiFi-based IoT communication

---

## Hardware Components
- ESP32 Development Board
- ADXL345 Accelerometer
- Ultrasonic Sensor (HC-SR04)
- Buzzer
- LED
- GPS Module (optional)
- Battery / Power supply

---

## Pin Connections

### ADXL345 Accelerometer (I2C)
| ADXL345 Pin | ESP32 Pin |
|-------------|-----------|
| VCC         | 3.3V      |
| GND         | GND       |
| SDA         | GPIO 21   |
| SCL         | GPIO 22   |

---

### Ultrasonic Sensor (HC-SR04)
| Sensor Pin | ESP32 Pin |
|------------|-----------|
| VCC        | 5V        |
| GND        | GND       |
| TRIG       | GPIO 5    |
| ECHO       | GPIO 18   |

---

### Buzzer
| Buzzer Pin | ESP32 Pin |
|------------|-----------|
| Positive   | GPIO 33   |
| Negative   | GND       |

---

### LED
| LED Pin | ESP32 Pin |
|---------|-----------|
| Positive (via resistor) | GPIO 25 |
| Negative                | GND      |

---

### GPS Module (Optional)
| GPS Pin | ESP32 Pin |
|---------|-----------|
| VCC     | 3.3V/5V   |
| GND     | GND        |
| TX      | RX2 (GPIO16) |
| RX      | TX2 (GPIO17) |

---

## Software Requirements
Install the following libraries in Arduino IDE:

- Adafruit Sensor
- Adafruit ADXL345
- WiFi (ESP32 built-in)
- WiFiClientSecure
- UniversalTelegramBot
- Wire

---

## How the System Works
1. The accelerometer detects motion.
2. Steps are counted based on acceleration thresholds.
3. When steps exceed the limit:
   - LED turns ON
   - Telegram alert is sent.
4. Ultrasonic sensor detects obstacles.
5. If an obstacle is close:
   - Buzzer activates
   - Telegram alert is sent.

---

## Telegram Alert Setup
1. Open Telegram and search for **BotFather**.
2. Create a new bot.
3. Copy the Bot Token.
4. Get your Chat ID.
5. Replace the values in the code:


---

## How to Upload Code
1. Open Arduino IDE.
2. Select **ESP32 board** from Tools → Board.
3. Connect ESP32 via USB.
4. Click **Upload**.

---

## Future Improvements
- GPS live tracking
- Mobile app integration
- Fall detection system
- Battery optimization

---

## Author
Hemasri  
Computer Science Engineering Student
