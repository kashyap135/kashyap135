

<div align="center">

# Saran Kashyap

### Electronics & Instrumentation Engineering · Embedded Systems · Robotics · Applied AI/ML

VNR Vignana Jyothi Institute of Engineering and Technology · Expected 2027  
Minor in Artificial Intelligence and Machine Learning

[Portfolio](https://kashyap135.github.io/portfolio/) · [LinkedIn](https://linkedin.com/in/saran-kashyap-332958337) · [Email](mailto:kashyapg2006@gmail.com)

</div>

---

## About

I'm an Electronics and Instrumentation Engineering student interested in what happens when software meets hardware — how firmware interacts with microcontrollers, how sensors translate the physical world into data, and how electronic systems come together to form reliable, intelligent products.

My work spans **embedded firmware, electronics, robotics, control systems, sensor processing, and applied machine learning**. I enjoy working across the stack, from low-level firmware on ESP32-class hardware to telemetry dashboards, simulations, and Python-based applications.

## Engineering Interests

| Embedded Systems & Firmware | Electronics & Integration |
|:---|:---|
| RTOS-based firmware, OTA updates, peripheral drivers, hardware bring-up | Sensor acquisition, communication interfaces, PCB prototyping, hardware-software integration |
| Robotics & Distributed Systems | Control, Signal Processing & AI |
| Multi-node coordination, wireless communication, inertial sensing | Kalman filtering, vehicle dynamics, applied ML, Edge AI |

## Technology Stack

| Area | Technologies |
|:---|:---|
| **Embedded & Firmware** | C, Embedded C, ESP-IDF, FreeRTOS, ESP32, ESP32-S3, PlatformIO |
| **Communication** | I2C, SPI, UART, PWM, ADC, ESP-NOW, LoRa, GSM, MQTT, HTTPS |
| **Control & Simulation** | MATLAB, Simulink, Kalman Filtering, Godot |
| **AI / ML** | Python, Scikit-learn, Pandas, NumPy, Joblib, Streamlit |
| **Software & Web** | JavaScript, TypeScript, Node.js, Express, MongoDB, HTML, CSS |
| **Hardware & Tools** | EasyEDA, PulseView, Git, GitHub, VS Code |

<sub>Currently exploring: STM32 development, KiCad, closed-loop robotic control, and embedded AI.</sub>

---

## Featured Engineering Projects

### 01 · FOTA — ESP32-S3 Firmware Update System

`ESP-IDF` `FreeRTOS` `C` `mbedTLS` `HTTPS`

A modular Over-the-Air firmware update framework built for ESP32-S3 using ESP-IDF 5.5.

- Separates HTTPS manifest polling and flash programming using dedicated FreeRTOS tasks and a queue.
- Implements semantic version validation with downgrade rejection.
- Streams firmware in 4096-byte chunks and verifies integrity using SHA-256.
- Uses dual OTA partitions with `PENDING_VERIFY` validation, health checks, commit, and automatic rollback.

**Focus:** Firmware architecture · OTA reliability · RTOS task coordination

---

### 02 · MajorV2V — Vehicle-to-Vehicle Robotics

`ESP32-S3` `ESP32` `ESP-NOW` `FreeRTOS` `MPU6050`

A distributed robotics system involving two microcontroller nodes communicating over connectionless ESP-NOW.

- Master node acquires MPU6050 telemetry and controls dual H-bridge motors using LEDC PWM.
- Broadcasts vehicle state and IMU data at 10 Hz.
- Election node monitors peer heartbeats and detects offline nodes.
- Implements priority-based master election and failover with RGB state indication.

**Focus:** Distributed embedded systems · Wireless communication · Robotics

---

### 03 · GPS-Enabled Fall Detection System

`ESP32` `ADXL345` `TinyGPS++` `Embedded C` `Signal Processing`

An embedded safety system combining accelerometer-based fall detection with GPS-enabled emergency alerts.

- Implements a three-stage detection pipeline: impact detection, post-impact stillness analysis, and resting posture verification.
- Uses a five-sample sliding variance calculation to distinguish falls from ordinary movement.
- Decodes live GPS coordinates and speed from a UART NMEA receiver.
- Serves sensor and GPS telemetry to a Leaflet/OpenStreetMap dashboard.
- Sends Twilio SMS alerts containing impact magnitude and GPS coordinates.

**Focus:** Sensor processing · Event detection · GPS telemetry · IoT safety

---

### 04 · Anti-lock Braking System Simulation

`MATLAB` `Simulink` `Control Systems` `Automotive Dynamics`

A quarter-vehicle ABS simulation studying wheel-slip regulation under different road conditions.

- Implements a Bang-Bang controller around an optimal target wheel-slip ratio of λ = 0.2.
- Models braking torque and wheel dynamics.
- Uses a parameterized friction-versus-slip lookup table.
- Evaluates system behavior across dry, wet, and icy road conditions.

**Focus:** Control systems · Automotive dynamics · Simulation

---

### 05 · ChurnAI — Customer Churn Prediction

`Python` `Scikit-learn` `Random Forest` `Streamlit`

A customer churn prediction pipeline using an ensemble learning approach.

- Combines Logistic Regression and Random Forest through a stacking ensemble.
- Uses a calibrated probability threshold rather than relying on the default 0.50 cutoff.
- Provides an interactive Streamlit application with prediction and threshold-margin diagnostics.

**Focus:** Applied machine learning · Model evaluation · Decision thresholds

---

### 06 · Disease Prediction — Symptom Classifier

`Python` `Scikit-learn` `KNN` `Logistic Regression` `Streamlit`

A symptom-based classification tool that combines two machine learning models.

- Uses Logistic Regression and KNN probability outputs with soft averaging.
- Applies feature scaling and label encoding.
- Predicts two candidate conditions and adaptively suggests follow-up symptoms to refine predictions.

**Focus:** Classification · Probability-based prediction · Interactive ML

---

## Additional Projects

| Project | Description |
|:---|:---|
| **MotionBat** | ESP32-S3 motion controller with MPU6050-based Kalman-filtered attitude estimation and a Godot 3D simulation. |
| **APIoT Smart Security** | RFID-based access controller with MQTT communication, OLED interface, and browser operations console. |
| **Product Development** | ESP32 / ESP32-S3 firmware experiments involving FreeRTOS, LoRa, and peripheral bring-up. |
| **Robot Car** | Dual-mode motor control using ESP32 gamepad input and ESP8266 Wi-Fi control. |
| **AI-Vault** | Browser extension using SHA-256 PIN locking and Shadow DOM isolation. |

---

## Engineering Experience

### Embedded Engineer Intern · Milieu Global Pvt. Ltd.

**January 2026 – October 2026 · Hyderabad**

- Developed multi-node ESP32 firmware for gas-monitoring applications using 433 MHz LoRa communication.
- Worked on sensor acquisition using TCA9548A I2C multiplexing and SPI interfaces.
- Integrated BME680, SCD41, oxygen sensing, and ADS1115 acquisition.
- Implemented SIM800-based GSM MQTT telemetry and Wi-Fi access-point threshold configuration.
- Worked on schematic and PCB prototyping using EasyEDA.

### Product Engineer Intern · Hasol Energy Pvt. Ltd.

**June 2025 – September 2025 · Hyderabad**

- Developed Embedded C firmware for a dual-axis solar tracking system.
- Worked on PWM-based motor control and real-time monitoring.
- Contributed to field performance analysis and tracking-control refinement.

---

## Currently Exploring

- STM32 firmware development and peripheral programming.
- Deeper understanding of embedded C and RTOS-based system design.
- Closed-loop control for multi-node robotic systems.
- Edge AI and intelligent embedded applications.

---

<div align="center">

### Let's Connect

Interested in embedded systems, electronics, robotics, firmware development, and intelligent hardware.

[Portfolio](https://kashyap135.github.io/portfolio/) · [LinkedIn](https://linkedin.com/in/saran-kashyap-332958337) · [Email](mailto:kashyapg2006@gmail.com)

</div>

