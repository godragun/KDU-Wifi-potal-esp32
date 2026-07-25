# KDU WiFi Portal (ESP32)

This is an ESP32-based Wi-Fi Captive Portal designed for the General Sir John Kotelawala Defence University (KDU). 

When a user connects to the broadcasted Wi-Fi network (`KDU WIFI FREE`), their device will automatically open a portal that prompts them to authenticate. The portal features a clean, responsive design styled with the KDU crest.

## Screenshot
![Captive Portal Screenshot](output%20images/Screenshot%202026-07-25%20204710.png)

## Features
- **Captive Portal:** Automatically intercepts network traffic and redirects connected users to the login page.
- **Embedded Assets:** The KDU crest is base64 encoded and embedded directly into the HTML, ensuring it loads without needing external internet access.
- **Credential Storage:** Captures login credentials for administrative demonstration or testing.

## Hardware Requirements
- ESP32 Development Board

## Setup
1. Open `KDUwifipotal.ino` in the Arduino IDE.
2. Select your ESP32 board and the corresponding COM port.
3. Compile and upload the sketch.
4. Connect to the `KDU WIFI FREE` network on your phone or PC to see the portal.
