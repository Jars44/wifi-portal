# WiFi Portal for ESP8266

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP8266-blue)](https://platformio.org/)
[![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU--v2-green)](https://www.espressif.com/en/products/som/esp8266)

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This repository contains PlatformIO firmware for a WiFi captive portal on ESP8266 boards. A visitor joins the open access point the board starts, the board answers DNS requests with its own address and redirects unmatched web requests to `/`, and the browser loads a login page served from the firmware itself. The visitor taps the Login button on that page. The button posts to `/login` with no username or password fields in the page, the firmware counts the login, the page plays a sound file the board serves from LittleFS, and the onboard LED shows how many logins the firmware currently counts. The implementation sits in one source file, `src/main.cpp`, with the HTML, CSS, and JavaScript for the page embedded in that file and the only file in the LittleFS image is `data/sound.mp3`.

## Project Contents

- `src/main.cpp`: the complete firmware. It includes `Arduino.h`, `ESP8266WiFi.h`, `ESPAsyncTCP.h`, `LittleFS.h`, `DNSServer.h`, and `ESPAsyncWebServer.h`. It starts the access point, the DNS server, and the web server, tracks logins with a small set of global variables, and drives the status LED. Details from the file:
  - `setup()`: sets `ledPin` as an output and writes it LOW, mounts the filesystem with `LittleFS.begin()`, calls `WiFi.softAP(ssid, password)`, reads the access point address with `WiFi.softAPIP()`, starts `dnsServer` on port 53 with the wildcard name `"*"`, registers the route handlers listed below, and calls `server.begin()`. The web server is a global `AsyncWebServer server(80)`.
  - `loop()`: calls `dnsServer.processNextRequest()` on every pass, decrements `userCount` by one when the timeout condition below is true, and sets the LED state from `userCount`.
  - Route handlers are lambdas registered in `setup()`. There are no separate named C++ handler functions:
    - `GET /`: sends `loginPage` with status 200 and content type `text/html`.
    - `GET /sound`: sends the LittleFS file `/sound.mp3` with content type `audio/mpeg`.
    - `POST /login`: increments `userCount`, stores `millis()` in `lastLoginTime`, and replies with status 200, content type `text/plain`, and the text `Login berhasil`. The handler reads no form fields and no request parameters.
    - Unmatched requests go to `server.onNotFound`, which redirects the request to `/`.
  - `loginPage`: a raw string literal assigned to a `const char*`. It holds the full page: a `<style>` block, the `<title>Login</title>`, a heading `Login ke WiFi`, the text `Silakan klik tombol di bawah untuk masuk ke jaringan WiFi`, a theme toggle button, and a Login button with class `login-btn`. The page has no `<form>` element and no `<input>` elements.
  - JavaScript in `loginPage`: `playSoundAndLogin()` runs when the Login button is clicked. It sends `fetch("/login", { method: "POST" })` and, only when the response is ok, sets the volume of the audio element with id `memeSound` to 1.0 and calls `play()` on it. That audio element loads its source from `/sound` and is hidden. `toggleTheme()` toggles the `dark-mode` class on the page body and swaps the inner HTML of the element with id `theme-icon`.
  - Login and LED state globals: `userCount` starts at 0, `lastLoginTime` stores the `millis()` value of the most recent accepted login or timeout decrement, `lastBlinkTime` stores the `millis()` value of the most recent LED toggle, and `ledState` starts false. `ledPin` is 2 (GPIO 2, D2 on NodeMCU). `userTimeout` is `5 * 60 * 1000`, so the timeout value is 5 minutes in milliseconds.
- `data/sound.mp3`: the only file in `data/`. PlatformIO builds it into the LittleFS filesystem image for the board. The firmware serves it at `GET /sound`, and the login page plays it after a successful `POST /login` response. There are no HTML, CSS, or JavaScript files in `data/` because the page lives in the `loginPage` string in `src/main.cpp`.
- `platformio.ini`: PlatformIO project configuration. The single environment is `[env:esp8266]` with `platform = espressif8266`, `board = nodemcuv2`, `framework = arduino`, `monitor_speed = 115200`, and `board_build.filesystem = littlefs`. Its `lib_deps` entries are `mathieucarbou/ESP Async WebServer@^3.0.6` and `me-no-dev/ESPAsyncTCP@^2.0.0`.
- `LICENSE`: MIT License text for this project.
- `README.md`: project description, route and handler inventory, running steps, settings, and troubleshooting notes.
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

The `src/` folder contains only `main.cpp`. The `data/` folder contains only `sound.mp3`. There are no `include/`, `lib/`, or `test/` folders in this repository on disk.

## Running the Project

**Prerequisites:**

- Hardware: ESP8266 NodeMCU v2 or compatible board. The build targets it through `board = nodemcuv2` in the `[env:esp8266]` environment.
- Software: PlatformIO IDE or CLI
- USB cable for programming the board

**Build and upload:**

1. Clone the repository:

   ```bash
   git clone https://github.com/Jars44/wifi-portal.git
   cd wifi-portal
   ```

2. Open the project in PlatformIO. Launch PlatformIO IDE and open the project folder, or use the PlatformIO CLI in the project directory.

3. Upload the firmware:

   ```bash
   platformio run --target upload
   ```

4. Upload the LittleFS filesystem image. This step writes the contents of `data/` to the board so the `/sound` route can serve `sound.mp3`. The filesystem type comes from `board_build.filesystem = littlefs` in `platformio.ini`:

   ```bash
   platformio run --target uploadfs
   ```

5. Monitor the board. This step is optional. The serial monitor speed comes from `monitor_speed = 115200` in `platformio.ini`:

   ```bash
   platformio device monitor
   ```

**Use the portal:**

1. After uploading, the ESP8266 creates a WiFi access point named **"UNKNOWN"** (open network). The name and password come from the `ssid` and `password` variables that `setup()` passes to `WiFi.softAP(ssid, password)`.
2. Connect any device (phone, laptop) to this WiFi network.
3. Open a web browser. The DNS server answers requests with the access point address, unmatched web requests redirect to `/`, and `GET /` serves the embedded login page.
4. Tap the Login button. The page sends a POST request to `/login` with no body and no credential fields, because the page contains no form and no input elements.
5. The firmware increments `userCount`, records the login time, and replies `Login berhasil`. When that response is ok, the page plays the sound from `/sound`, which serves `data/sound.mp3` from LittleFS, and the board shows the login count on the onboard LED.

The LED logic in `loop()` uses `ledPin` and `userCount`:

- `userCount` is 0: the LED stays LOW. Off, no users counted.
- `userCount` is 1: the LED stays HIGH. Steady on, 1 user counted.
- `userCount` is greater than 1: the LED blinks. Each pass computes the interval as `1000 / userCount` milliseconds and toggles `ledState` when that interval has elapsed since `lastBlinkTime`, so the blink rate rises as the count rises.

Login expiry uses one shared timestamp. When `userCount` is greater than 0 and at least `userTimeout` milliseconds have passed since `lastLoginTime`, `loop()` decrements `userCount` by one and resets `lastLoginTime` to the current `millis()` value. The firmware does not store a separate expiry time per login.

**Change settings in `src/main.cpp`:**

Edit the `ssid` and `password` variables in `src/main.cpp` to change the access point configuration. `setup()` passes those two variables to `WiFi.softAP(ssid, password)`. Leave the password variable empty for an open network.

Modify the user session timeout:

```cpp
const unsigned long userTimeout = 5 * 60 * 1000;  // 5 minutes in milliseconds
```

Change the LED pin if needed:

```cpp
const int ledPin = 2;  // GPIO 2 (D2 on NodeMCU)
```

After changes, rebuild and upload the firmware:

```bash
platformio run --target upload
```

Run the filesystem upload again when a file in `data/` changes, so the LittleFS image on the board matches the folder:

```bash
platformio run --target uploadfs
```

**How the firmware works:**

- `setup()` mounts LittleFS, starts the access point with `WiFi.softAP(ssid, password)`, starts the DNS server on port 53 with the wildcard name `"*"`, registers the four handlers (`GET /`, `GET /sound`, `POST /login`, and the `server.onNotFound` redirect to `/`), and calls `server.begin()` on the `AsyncWebServer` bound to port 80.
- `GET /` sends the `loginPage` raw string as `text/html`. The page, its styles, the `playSoundAndLogin()` function, and the `toggleTheme()` function all live in that string in `src/main.cpp`.
- `GET /sound` sends `/sound.mp3` from LittleFS as `audio/mpeg`. The page audio element with id `memeSound` points at `/sound`.
- `POST /login` only updates `userCount` and `lastLoginTime` and replies `Login berhasil`. The page plays the sound only after an ok response to that POST.
- `loop()` processes DNS requests, applies the shared `lastLoginTime` timeout decrement, and drives the LED from `userCount` as described under **Use the portal**.

Libraries used by the project, from `lib_deps` in `platformio.ini` and the headers in `src/main.cpp`:

- ESP Async WebServer, entry `mathieucarbou/ESP Async WebServer@^3.0.6`: provides `AsyncWebServer`, `AsyncWebServerRequest`, and the `server.on` and `server.onNotFound` registration calls. The older upstream link from earlier documentation is [ESP Async WebServer](https://github.com/me-no-dev/ESPAsyncWebServer).
- [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP), entry `me-no-dev/ESPAsyncTCP@^2.0.0`: Async TCP library, included through `ESPAsyncTCP.h`.
- LittleFS: included through `LittleFS.h`, selected by `board_build.filesystem = littlefs`. It holds `sound.mp3` on the board and is not a `lib_deps` entry.

**Fix common problems:**

- Filesystem not mounting: Make sure the LittleFS data is uploaded. Run `platformio run --target uploadfs` so `sound.mp3` from `data/` is present in the filesystem image.
- No sound after login: The page plays audio only when the `POST /login` response is ok. Check that the login reply arrives, then check that `GET /sound` can serve `/sound.mp3`, which requires the filesystem upload from the previous item.
- No captive portal: Verify the device is connected to the correct WiFi network. The board starts its DNS server on port 53 and redirects unmatched web requests to `/`.
- LED not working: Check the pin connections and the GPIO number used for the LED, which is the `ledPin` value in `src/main.cpp`.
- Login count stays wrong after logins stop: Expiry uses the single `lastLoginTime` value. Each timeout pass decrements `userCount` by one user and resets that timestamp.

Use the serial monitor for detailed logs:

```bash
platformio device monitor
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
