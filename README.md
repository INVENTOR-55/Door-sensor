# ESP32 Smart Door Sensor & Local Alarm System (ESPHome)

An advanced, ESPHome-powered smart door monitor and security solution built on the ESP32 platform. The key feature of this project is its **local fail-safe automation logic**: all security states, LED indications, and buzzer alerts run entirely on-chip. If your Wi-Fi network goes down or Home Assistant crashes, the alarm system remains fully functional and will still sound the buzzer if the door is breached.

---

## Project Gallery

Here is how the project looks in action:

| Finished Device (Exterior) | Internal Electronics (View 1) |
| :---: | :---: |
| ![Finished Device](images/00.jpg) | ![Internal View 1](images/01.jpg) |

| Internal Electronics (View 2) | Reed Switch Above the Door |
| :---: | :---: |
| ![Internal View 2](images/02.jpg) | ![Reed Switch Installation](images/03.jpg) |

### Home Assistant Dashboard Integration
![Home Assistant UI](images/04.jpg)

---

## 🛠️ Features

- **Local Autonomy:** Security logic (`Idle`, `Armed`, `Alarm`) is handled directly on the ESP32 using ESPHome scripts and lambdas. Zero reliance on network stability for core safety.
- **Dynamic LED Feedback:**
  - **Red LED (GPIO):** Slow flashing (1s interval) when the system is armed; rapid flashing (400ms interval) during an active alarm.
  - **Green LED (PWM/LEDC):** Soft, power-efficient dim glow (1% brightness) when the system is safe/idle.
- **Audio Siren:** A passive buzzer driven via hardware PWM (`ledc`) that sounds at 80% volume during a breach.
- **Climate Tracking:** Built-in DHT11 sensor logging ambient room temperature and humidity every 30 seconds.
- **Home Assistant Synchronization:** Bidirectional state control. You can arm/disarm the system via a template switch on the device or through an `input_boolean.alarm_lock` entity in Home Assistant.

---

## Hardware & Pinout Configuration

The system is configured to use the following GPIO mapping on a standard ESP32 Development Board:

| Component | ESP32 Pin | ESPHome Platform | Mode / Details |
| :--- | :--- | :--- | :--- |
| **Red LED** | `GPIO21` | `gpio` | Digital Output (Status indicator) |
| **Green LED** | `GPIO17` | `ledc` | PWM Output (1000 Hz, dimmable) |
| **Passive Buzzer** | `GPIO16` | `ledc` | PWM Output (2000 Hz, frequency-driven tone) |
| **Door Sensor** | `GPIO15` | `gpio` | `INPUT_PULLDOWN`, `inverted: true` (Reed switch) |
| **DHT11 Sensor** | `GPIO4` | `dht` | Climate data collector (30s update interval) |

---

## State Machine & Logic

The device automatically toggles between three operational modes based on the state of the door sensor and the Home Assistant lock entity:

1. **Idle Mode (`idle_mode`)**
   - Triggered when the alarm is *disarmed* (`ha_lock` is OFF).
   - Red LED and Buzzer are turned off.
   - Green LED shines at a comfortable 1% brightness.
2. **Armed Mode (`armed_mode`)**
   - Triggered when the alarm is *armed* (`ha_lock` is ON) and the door is *closed*.
   - Green LED and Buzzer are turned off.
   - Red LED flashes slowly to indicate the perimeter is secured.
3. **Alarm Mode (`alarm_mode`)**
   - Triggered instantly if the alarm is *armed* AND the door *opens*.
   - Red LED flashes rapidly.
   - Passive buzzer activates at 80% volume to alert the household.

---

## Installation & Setup

### 1. Prerequisites
Ensure you have ESPHome installed (either as a Home Assistant Add-on or via command-line interface).

### 2. Secret Credentials
To protect your sensitive data, this project utilizes ESPHome's secret management. Create a file named `secrets.yaml` in your ESPHome directory and add your credentials:

```yaml
wifi_ssid: "Your_Actual_WiFi_Name"
wifi_password: "Your_Secret_WiFi_Password"
