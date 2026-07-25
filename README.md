# KDU WiFi Portal (ESP32)

This is an ESP32-based Wi-Fi Captive Portal designed for the General Sir John Kotelawala Defence University (KDU).

When a user connects to the broadcasted Wi-Fi network (`KDU WIFI FREE`), their device will automatically open a portal that prompts them to authenticate. The portal features a clean, responsive design styled with the KDU crest.

> **Disclaimer:** This project is strictly for educational and authorized penetration testing purposes only. Use it only on your own networks and devices. Unauthorized use against others is illegal.

---

## Screenshot
![Captive Portal Screenshot](output%20images/Screenshot%202026-07-25%20204710.png)

---

## How It Works

### 🔗 Captive Portal
When someone connects to **KDU WIFI FREE**, the ESP32 intercepts their connection and automatically redirects them to the KDU login page — no manual navigation required.

### 🔑 Credential Capturing
When a user enters their **Username** and **Password** and clicks **"Continue"**:
- The credentials are **permanently saved** to the ESP32's internal memory (**EEPROM**).
- The **built-in LED blinks** as a visual confirmation that new credentials have been captured.

### 🖥️ Secret Control Panels
While connected to the network, you can access hidden admin pages by typing the following addresses into your browser:

| URL | Action |
|-----|--------|
| `172.0.0.1/pass` | 👁️ View all captured usernames and passwords |
| `172.0.0.1/clear` | 🗑️ Delete / clear all saved credentials |
| `172.0.0.1/ssid` | ✏️ Change the Wi-Fi network name (SSID) |

---

## Features
- **Captive Portal:** Automatically intercepts network traffic and redirects connected users to the login page.
- **Embedded Assets:** The KDU crest is base64 encoded and embedded directly into the HTML, ensuring it loads without needing external internet access.
- **Persistent Credential Storage:** Captured credentials are written to EEPROM and survive device reboots.
- **LED Indicator:** The ESP32's built-in LED blinks each time new credentials are saved.
- **Admin Control Panel:** Hidden web endpoints allow viewing, clearing credentials, and changing the SSID remotely.

---

## Hardware Requirements
- ESP32 Development Board

---

## Setup
1. Open `KDUwifipotal.ino` in the Arduino IDE.
2. Select your ESP32 board and the corresponding COM port.
3. Compile and upload the sketch.
4. Connect to the `KDU WIFI FREE` network on your phone or PC to see the portal.
5. Access the admin panels via `172.0.0.1/pass`, `172.0.0.1/clear`, or `172.0.0.1/ssid` while connected.
