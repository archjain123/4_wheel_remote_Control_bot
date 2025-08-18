# 🚗 4-Wheeled Remotely Controlled Robot

A simple but robust Arduino-based **4-wheeled robot** that can be controlled remotely.  
The project is designed with a focus on **ease of setup, modularity, and extendability** for students, hobbyists, and engineers experimenting with robotics.

---

## 📌 Features
- 4 DC motor drive (two on each side for differential steering).
- Remote-controlled operation (Bluetooth / RF / Wi-Fi — configurable).
- Simple Arduino codebase (no external libraries required).
- Easy to expand with sensors (ultrasonic, IR, etc.).

---

## 🛠️ Hardware Requirements
- **Microcontroller**: Arduino Uno / Nano / Mega  
- **Motor Driver**: L298N or L293D  
- **Motors**: 4 × DC geared motors (with wheels)  
- **Chassis**: 4WD robot chassis  
- **Power Supply**: 7.4V LiPo / 9V battery pack  
- **Remote Control Module** (choose one depending on your design):
  - HC-05 Bluetooth module (for smartphone control)
  - RF 433MHz transmitter/receiver
  - ESP8266 / ESP32 (for Wi-Fi control)

Optional:
- Ultrasonic sensor (for obstacle avoidance experiments)
- IR sensors (for line following)

---

## 🔌 Circuit / Wiring
- **Motor connections**:  
  - Left motors → Motor driver OUT1 & OUT2  
  - Right motors → Motor driver OUT3 & OUT4  
- **Motor driver inputs**: Connect IN1–IN4 to Arduino digital pins (see `Main.ino`).  
- **Enable pins**: Connect to Arduino PWM pins for speed control.  
- **Remote module**: Connect RX/TX (or digital pins depending on module).  

📍 *A wiring diagram will be added here*  
`/docs/wiring_diagram.png`

---

## 💻 Software Setup
1. Install [Arduino IDE](https://www.arduino.cc/en/software).  
2. Clone this repository:  
   ```bash
   git clone https://github.com/your-username/4wd-robot.git
   cd 4wd-robot
