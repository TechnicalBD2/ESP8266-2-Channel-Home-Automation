ESP8266 2-Channel Home Automation System
Project Video link https://youtu.be/jlkL8dP4WdI?si=xzk_HzW-ff7uGVoM
<p align="center">
  <b>TECHNICAL BD</b><br>
  Smart IoT & Home Automation Projects
</p><p align="center">
  A Wi-Fi Based Home Automation System Using ESP8266 and 2-Channel Relay Module.
</p>---

About The Project

This project is a simple and user-friendly Wi-Fi-based home automation system built using the ESP8266 microcontroller and a 2-channel relay module.

It allows users to control two electrical devices wirelessly through a web-based dashboard using a smartphone, tablet, or computer.

The ESP8266 creates its own Wi-Fi access point, so no external Wi-Fi router or internet connection is required.

The web dashboard features a modern cyber-style interface with interactive 3D relay control buttons and Dark/Light theme switching.

Features

- ESP8266 Wi-Fi Access Point.
- Two Independent Relay Controls.
- Wireless Device Control.
- Responsive Web Dashboard.
- Modern Cyber-Style UI.
- 3D Circular ON/OFF Buttons.
- Dark Mode and Light Mode.
- Theme Preference Saved Using Local Storage.
- No Internet Connection Required.
- Smartphone and Computer Compatible.

Hardware Requirements

Component| Quantity
ESP8266 NodeMCU| 1
2-Channel Relay Module| 1
Jumper Wires| As required
Power Supply| 1
Smartphone or Computer| 1

Pin Configuration

ESP8266 Pin| Relay Module
D1 (GPIO5)| IN1
D2 (GPIO4)| IN2
VIN / Suitable Supply| Relay VCC
GND| Relay GND

Relay Type: Active LOW

- LOW = Relay ON
- HIGH = Relay OFF

Software Requirements

- Arduino IDE or ArduinoDroid
- ESP8266 Board Package
- ESP8266WiFi Library
- ESP8266WebServer Library

The ESP8266WiFi and ESP8266WebServer libraries are included with the ESP8266 Arduino core.

Wi-Fi Configuration

The ESP8266 creates a Wi-Fi network with the following default credentials:

Setting| Value
Wi-Fi SSID| Home_Automation
Password| 12345678
IP Address| 192.168.4.1
Port| 80

Note: Change the default password before deploying the project. Do not publish personal Wi-Fi credentials.

Installation & Setup

1. Install Arduino IDE or ArduinoDroid.
2. Install the ESP8266 board package.
3. Connect your ESP8266 NodeMCU to your computer or smartphone.
4. Select the correct ESP8266 board and COM port.
5. Copy the source code from this repository.
6. Upload the code to your ESP8266.
7. Wait for the ESP8266 to start its Wi-Fi access point.
8. Connect your smartphone to "Home_Automation".
9. Open a web browser.
10. Visit "http://192.168.4.1".

You can now control both relay channels from the web dashboard.

How It Works

1. ESP8266 starts in Wi-Fi Access Point mode.
2. The web server runs on port 80.
3. A smartphone connects to the ESP8266 Wi-Fi network.
4. The browser loads the HTML/CSS/JavaScript dashboard.
5. Clicking a relay button sends an HTTP request.
6. ESP8266 processes the request and changes the corresponding GPIO output.
7. The relay switches ON or OFF.

Project Structure

ESP8266-2-Channel-Home-Automation/
│
├── ESP8266_Home_Automation.ino
├── README.md
└── LICENSE

Dashboard Preview

The web interface includes:

- Technical BD branding.
- Home Automation Project header.
- Relay 1 control card.
- Relay 2 control card.
- Glowing ON/OFF buttons.
- Dark/Light theme switch.

Safety Precautions

- Use an appropriate power supply.
- Check relay module voltage compatibility.
- Verify all connections before powering the circuit.
- Mains electricity can cause serious injury or fire. Use proper electrical enclosures and insulation, and have mains wiring handled by a qualified electrician.
- Never touch exposed electrical connections while powered.

Future Improvements

- Three or Four Channel Relay Support.
- Device Status Monitoring.
- Wi-Fi Configuration Page.
- Improved Mobile Dashboard.
- Additional IoT Automation Features.

Developer

TECHNICAL BD

YouTube Channel: https://www.youtube.com/@technicalbdvrj

Support

If you find this project useful:

- Give this repository a ⭐ Star.
- Fork the repository.
- Share it with other IoT enthusiasts.

---

<p align="center">
  <b>TECHNICAL BD</b><br>
  Learn • Build • Innovate
</p>
