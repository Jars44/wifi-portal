# WiFi Portal for ESP8266

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP8266-blue)](https://platformio.org/)
[![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU--v2-green)](https://www.espressif.com/en/products/som/esp8266)

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This repository contains PlatformIO firmware for a WiFi captive portal on ESP8266 boards. The firmware starts an open access point named "UNKNOWN", redirects connected devices to a login page, and tracks each session until a timeout ends it. The project uses `src/main.cpp` for the firmware logic, `data/sound.mp3` for the login sound, LittleFS for files served by the board, and `platformio.ini` for the PlatformIO configuration.

## Project Contents

- `src/main.cpp`: firmware source. It sets the access point name and password, handles connected users and the timeout, redirects requests to the login page, serves files with LittleFS, and drives the onboard LED. The login page has a responsive layout with a light/dark mode toggle.
- `data/sound.mp3`: sound file the board plays after a successful login.
- `platformio.ini`: PlatformIO project configuration for the ESP8266 build.
- `LICENSE`: MIT License text for this project.
- `README.md`: project description, running steps, settings, and troubleshooting notes.
- `CONTRIBUTING.md`: steps for forks, feature branches, hardware tests, and pull requests.
- `CODE_OF_CONDUCT.md`: community standards and the reporting contact for this repository.
- `SECURITY.md`: security reporting notes for this exploration project.
- `.github/PULL_REQUEST_TEMPLATE.md`: pull request template for changes.
- `.gitignore`: ignored PlatformIO build output and VS Code files.

## Project Structure

```text
.github/
.gitignore
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
data/
platformio.ini
src/
```

## Running the Project

**Prerequisites:**

- Hardware: ESP8266 NodeMCU v2 or compatible board
- Software: PlatformIO IDE or CLI
- USB cable for programming the board

**Build and upload:**

1. Clone the repository:

   ```bash
   git clone https://github.com/Jars44/wifi-portal.git
   cd wifi-portal
   ```

2. Open the project in PlatformIO. Launch PlatformIO IDE and open the project folder, or use the PlatformIO CLI in the project directory.

3. Build and upload the firmware:

   ```bash
   platformio run --target upload
   ```

4. Monitor the board. This step is optional:

   ```bash
   platformio device monitor
   ```

**Use the portal:**

1. After uploading, the ESP8266 creates a WiFi access point named **"UNKNOWN"** (open network).
2. Connect any device (phone, laptop) to this WiFi network.
3. Open a web browser. The device redirects the browser to the login page automatically.
4. Use the login button to authenticate.
5. The board plays the login sound from `data/sound.mp3` and shows the connection state on the onboard LED.

The LED shows these states:

- Off: No users connected
- Steady on: 1 user connected
- Blinking, faster with more users: Multiple users connected

**Change settings in `src/main.cpp`:**

Edit `src/main.cpp` to change the access point configuration:

```cpp
const char* ssid = "Your_Custom_SSID";      // Access point name
const char* password = "";                  // Leave empty for open network
```

Modify the user session timeout:

```cpp
const unsigned long userTimeout = 5 * 60 * 1000;  // 5 minutes in milliseconds
```

Change the LED pin if needed:

```cpp
const int ledPin = 2;  // GPIO 2 (D2 on NodeMCU)
```

After changes, rebuild and upload:

```bash
platformio run --target upload
```

**How the firmware works:**

- The DNS server redirects all queries to the device IP address for the captive portal.
- The async web server handles HTTP requests.
- LittleFS stores the files the board serves, including `data/sound.mp3`.
- User tracking ends a session after the timeout set in `src/main.cpp`.
- The LED blink speed changes in proportion to the user count.

Libraries used by the project:

- [ESP Async WebServer](https://github.com/me-no-dev/ESPAsyncWebServer): Async HTTP server
- [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP): Async TCP library
- LittleFS: Embedded filesystem

**Fix common problems:**

- Filesystem not mounting: Make sure the LittleFS data is uploaded.
- No captive portal: Verify the device is connected to the correct WiFi network.
- LED not working: Check the pin connections and the GPIO number used for the LED.

Use the serial monitor for detailed logs:

```bash
platformio device monitor
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
