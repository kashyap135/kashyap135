# G. Saran Kashyap Godavarti

**Electronics & Instrumentation Engineering Undergraduate** · **VNR Vignana Jyothi Institute of Engineering and Technology** (Expected 2027)  
**Minor:** Artificial Intelligence and Machine Learning

[![Portfolio](https://img.shields.io/badge/Portfolio-kashyap135.github.io-0A5FA3?style=flat-square)](https://kashyap135.github.io/portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Saran%20Kashyap-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saran-kashyap-332958337)
[![Email](https://img.shields.io/badge/Email-kashyapg2006%40gmail.com-334155?style=flat-square)](mailto:kashyapg2006@gmail.com)

I am an Electronics and Instrumentation Engineering student working across **embedded firmware, electronics, robotics, control systems, and applied machine learning**, with a focus on building reliable, well-instrumented intelligent systems. Alongside bare-metal/RTOS firmware in C on ESP32-class hardware, I also build **full-stack web dashboards, desktop/simulation software, and Python/ML applications**—bridging low-level hardware with end-user software.

---

## Technical Focus

- **Embedded Systems & Firmware Architecture** — RTOS task decomposition, OTA lifecycle reliability, hardware bring-up, and deterministic peripheral drivers
- **Hardware–Software Integration** — End-to-end sensor acquisition, wireless telemetry links, and host-side visualization/control interfaces
- **Robotics & Distributed Systems** — Multi-node V2V coordination, inertial sensing, and closed-loop actuation
- **Sensor Fusion, Control & Signal Processing** — Attitude estimation (Kalman filtering), threshold/cooldown event logic, and Simulink vehicle control dynamics
- **Applied AI / ML** — Ensemble modeling, threshold calibration, and interactive decision-support tools

---

## Expertise & Technology Stack

| Category | Used in Projects & Internships | Currently Learning | Areas of Interest |
|---|---|---|---|
| **Embedded & Firmware** | C, Embedded C, ESP-IDF, FreeRTOS (tasks, queues, notifications), ESP32 / ESP32-S3, PlatformIO, Arduino *(prototyping)* | STM32CubeIDE (HAL GPIO/UART bring-up) | Deterministic firmware architecture, bootloader & fault recovery |
| **Protocols & Buses** | I2C, SPI, UART, PWM (LEDC), ADC, Wi-Fi, ESP-NOW, LoRa, GSM, MQTT (TLS), HTTPS / mbedTLS | — | Deterministic industrial & wireless fieldbus integration |
| **Control, Robotics & ML** | MATLAB / Simulink, Python, Scikit-learn, Pandas, NumPy, Joblib, Streamlit, Kalman filtering | Closed-loop multi-node robotic control | Embedded AI / Edge AI, autonomous multi-node robotics |
| **Software & Full-Stack** | TypeScript / JavaScript, Node.js, Express, MongoDB, HTML/CSS, GDScript (Godot) | — | Real-time telemetry dashboards & hardware-in-the-loop simulation |
| **Hardware & Tooling** | EasyEDA (schematics & PCB prototyping), Git / GitHub, VS Code, PulseView | KiCad | Mixed-signal hardware debugging, industrial instrumentation |

---

## Featured Engineering Projects

### 1. [FOTA — ESP32-S3 Firmware OTA System](https://github.com/kashyap135/FOTA)
`ESP-IDF` · `FreeRTOS` · `C` · `mbedTLS` · `HTTPS`

Modular Over-the-Air firmware update framework for ESP32-S3 (`esp32-s3-devkitc-1-n16r8v`) built with ESP-IDF 5.5 and FreeRTOS.
- Decouples HTTPS `cJSON` manifest polling (`http_task`, exponential backoff `2s/4s/8s`) from flash programming (`ota_task`) via a FreeRTOS queue.
- Enforces `MAJOR.MINOR.PATCH` semantic version comparison with downgrade rejection and streaming `4096`-byte `mbedtls_sha256` verification into dual OTA partitions (`ota_0`/`ota_1` + `factory`).
- Implements `ESP_OTA_IMG_PENDING_VERIFY` boot inspection with a `30 s` soak-test `health_task` that commits valid images or triggers automatic rollback and reboot.

### 2. [MajorV2V — Vehicle-to-Vehicle Robotics](https://github.com/kashyap135/MajorV2V)
`ESP-IDF` · `FreeRTOS` · `ESP-NOW` · `I2C` · `LEDC PWM`

Distributed multi-node V2V robotics architecture spanning ESP32-S3 and ESP32 nodes over connectionless **ESP-NOW** broadcast.
- **Master Vehicle Node (`master_node`)**: Acquires 6-axis `MPU6050` IMU telemetry (`400 kHz` I2C, `100 Hz` ODR), drives dual H-bridge motors via `20 kHz` 10-bit LEDC PWM, and broadcasts `v2v_packet_t` state/IMU frames at `10 Hz`.
- **Cluster Coordination Node (`election_node`)**: Implements `500 ms` periodic heartbeats, `2000 ms` peer-offline detection, priority-based master election/failover, and synchronized RGB state indication.

### 3. [Fall Detection System](https://github.com/kashyap135/Fall-Detection-System)
`ESP32` · `ADXL345` · `TinyGPS++` · `Embedded C` · `Signal Processing`

ESP32-based wearable fall detection and GPS-enabled emergency alert system combining an **ADXL345** (`±16g`, I2C) accelerometer and a `9600`-baud NMEA UART GPS receiver (`TinyGPS++`, `SoftwareSerial` on `GPIO 16/17`).
- Implements a 3-phase detection pipeline (`advancedFallDetection`): impact trigger (`|a| > 5.5`), post-impact stillness via 5-sample sliding acceleration variance (`totalVar < 0.1` within `300–1000 ms`), and resting posture verification (`30 s` cooldown, `GPIO 5` debounced reset).
- Continuously decodes live GPS coordinates and speed (`km/h`), serving `/readADXL345` and `/readGPS` JSON telemetry to an embedded Leaflet/OpenStreetMap web dashboard and dispatching Twilio REST SMS alerts containing impact magnitude and live GPS coordinates (`getLocationString()`).

### 4. [ABS — Anti-lock Braking System Simulation](https://github.com/kashyap135/ABS-using-MAtlab)
`MATLAB` · `Simulink` · `Control Systems` · `Automotive Dynamics`

Closed-loop automotive ABS simulation modeled in **MATLAB / Simulink** (`ABS_demo.slx`) using a quarter-vehicle dynamic model.
- Implements a **Bang-Bang controller** modulating brake torque around an optimal target relative wheel slip ratio ($\lambda = 0.2$) based on vehicle speed vs. wheel angular dynamics.
- Uses a parameterized **$\mu$-slip lookup table** with switchable friction scaling across **dry, wet, and icy** road surfaces to evaluate wheel lock-up prevention and stopping distance.

### 5. [ChurnAI — Customer Churn Prediction](https://github.com/kashyap135/churnAI)
`Python` · `Scikit-learn` · `Stacking Ensemble` · `Pandas` · `Streamlit`

Applied machine learning pipeline for customer churn risk prediction trained on the Telco Customer Churn dataset (`WA_Fn-UseC_-Telco-Customer-Churn.csv`).
- Uses a **Logistic Regression + Random Forest stacking ensemble** (`churn_stacking_model.pkl`) paired with a **calibrated probability decision threshold** (`churn_threshold.pkl`) instead of a default `0.50` cutoff.
- Served via an interactive **Streamlit** application (`app.py`) evaluating tenure, contract structure, add-on services, and billing features with real-time threshold-margin diagnostics.

### 6. [Disease Prediction — Clinical Symptom Classifier](https://github.com/kashyap135/disease-prediction)
`Python` · `Scikit-learn` · `Logistic Regression` · `KNN` · `Streamlit`

Applied ML symptom-to-condition prediction tool combining **`LogisticRegression`** and **`KNeighborsClassifier`** probability outputs over binary symptom vectors.
- Applies `StandardScaler` normalization, `LabelEncoder` target decoding, and soft probability averaging `(lr_pred + knn_pred) / 2` across both models.
- Features a conversational **Streamlit** workflow (`app.py`) that parses user symptom inputs, predicts top-2 candidate conditions, and adaptively suggests up to 6 discriminating follow-up symptoms to refine classification.

---

## Engineering Experience

- **Embedded Engineer Intern** — *Milieu Global Pvt. Ltd.* (Jan 2026 – Present, Hyderabad)  
  Developed multi-node ESP32 + `433 MHz` LoRa gas-monitoring firmware, `TCA9548A` I2C-multiplexed and SPI sensor acquisition pipelines (`BME680`, `SCD41`, `O2`, `ADS1115`), GSM (`SIM800`) MQTT cloud telemetry, Wi-Fi AP threshold configuration, and EasyEDA schematic/PCB prototyping.
- **Product Engineer Intern** — *Hasol Energy Pvt. Ltd.* (Jun 2025 – Sep 2025, Hyderabad)  
  Developed Embedded C firmware for a dual-axis solar tracker covering PWM motor control, real-time monitoring, and field performance analysis to refine tracking control algorithms.

---

## Additional & Supporting Projects

- **MotionBat** *(ESP32-S3 + Godot 4.7)* — ESP-IDF `MPU6050` Kalman-filtered attitude estimation and swing state machine streaming `50 Hz` JSON over a serial-to-UDP bridge into a `240 Hz` 3D simulation engine.
- **APIoT Smart Security** *(ESP32 + TLS MQTT)* — RFID access controller (`MFRC522`, `SSD1306`, NVS whitelist) synchronized via EMQX TLS MQTT with a browser operations console.
- [**product-development**](https://github.com/kashyap135/product-development) — ESP32 / ESP32-S3 FreeRTOS, multi-node LoRa, and peripheral bring-up prototypes.
- [**Robot-car**](https://github.com/kashyap135/Robot-car) — Dual-mode motor control firmware (ESP32 Bluepad32 gamepad LEDC PWM and ESP8266 Wi-Fi control).
- [**AI-vault**](https://github.com/kashyap135/AI-vault) — Local-first browser extension providing SHA-256 PIN locking and Shadow DOM isolation across AI web interfaces.

---

## Contact

- **Portfolio:** [kashyap135.github.io/portfolio](https://kashyap135.github.io/portfolio/)
- **LinkedIn:** [linkedin.com/in/saran-kashyap-332958337](https://www.linkedin.com/in/saran-kashyap-332958337)
- **Email:** [kashyapg2006@gmail.com](mailto:kashyapg2006@gmail.com)
