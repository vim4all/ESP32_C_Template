<div align="center">

# 📡 ESP32 C Template

**A minimal ESP-IDF v6 project in C for the ESP32-S3: build, flash and debug over the chip's own USB**

[![Guide](https://img.shields.io/badge/guide-step_by_step-0D9488)](https://vim4all.github.io/posts/ESP32-C-Template/)
![ESP32-S3](https://img.shields.io/badge/ESP32-S3-E7352C?logo=espressif&logoColor=white)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v6.0.1-E7352C?logo=espressif&logoColor=white)
![C](https://img.shields.io/badge/C-FreeRTOS-A8B9CC?logo=c&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-Ninja-064F8C?logo=cmake&logoColor=white)
![OpenOCD](https://img.shields.io/badge/OpenOCD-USB--JTAG-2E7D32)
![Dev Container](https://img.shields.io/badge/Dev_Container-espressif%2Fidf-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25626044.svg)](https://doi.org/10.5281/zenodo.25626044)

</div>

---

> [!NOTE]
> **What it is.** A starting point for ESP32-S3 firmware in C with ESP-IDF v6: the standard CMake project layout, one script per step, and OpenOCD debugging. Click **Use this template** on GitHub, rename it and start writing firmware.
>
> **What it does.** A FreeRTOS task blinks two LEDs (GPIO 4 and 5) through a small GPIO helper module and logs to the console.
>
> **No adapter needed.** Flashing, the serial console and JTAG debugging all go through the ESP32-S3's native USB port (`/dev/ttyACM0`). A full walkthrough is in the [step-by-step guide](https://vim4all.github.io/posts/ESP32-C-Template/). It's the ESP32 counterpart of [STM32_C_Template](https://github.com/vim4all/STM32_C_Template).

## ✨ What's inside

- 📦 **ESP-IDF v6.0.1** CMake project, target `esp32s3`, 4 MB flash
- 🔌 **One USB cable**: the built-in USB Serial/JTAG handles flashing, console and debugging
- 💡 **LED helper module** (`main/espGPIO.c/.h`): `my_led_initialize`, `my_led_blink`, `my_led_set`. The STM32 template has the same API
- 🧵 **FreeRTOS task** example in `main/main.c`
- 🛠️ **One script per step**: install ESP-IDF, build + flash, serial console, OpenOCD
- 🐞 **OpenOCD settings explained**: `run_openocd.sh` documents the two non-obvious ones needed for a dual-core app to boot and debug
- 🐳 **Dev container** (`espressif/idf:v6.0.1`) with the ESP-IDF and C/C++ VS Code extensions

## 🎯 Target

| Item | Setting |
|---|---|
| Chip | **ESP32-S3**, dual-core Xtensa LX7, 4 MB flash |
| Framework | **ESP-IDF v6.0.1**, FreeRTOS |
| LED1 | **GPIO 4** |
| LED2 | **GPIO 5** |
| Console | USB Serial/JTAG, `/dev/ttyACM0`, 115200 baud |
| Debug | Built-in USB-JTAG (GPIO 19/20), OpenOCD `board/esp32s3-builtin.cfg` |

## 🗺️ How it fits together

```mermaid
flowchart LR
    SRC["main/main.c<br/>main/espGPIO.c"] --> IDF["ESP-IDF build<br/>idf.py build"]
    CFG["sdkconfig.defaults"] --> IDF
    IDF --> BIN["build/<br/>ESP32_C_Template.bin"]
    BIN -- "esptool over USB<br/>./run_flash.sh" --> MCU(["ESP32-S3"])
    MCU -- "USB Serial/JTAG<br/>./run_terminal.sh" --> PC(["Serial console"])
    DBG(["Debugger"]) -. "USB-JTAG · GDB :3333<br/>./run_openocd.sh" .-> MCU
```

## 🚀 Quick start

Click **Use this template** on GitHub to get a copy with its own history, or clone it:

```bash
git clone https://github.com/vim4all/ESP32_C_Template.git my_project
cd my_project

./install_esp_idf.sh      # once: ESP-IDF v6.0.1 into ~/esp/esp-idf (Debian/Ubuntu),
                          # then log out and back in once (dialout group)
./run_rebuild.sh          # build and flash
./run_terminal.sh         # serial console (exit: Ctrl-A Ctrl-X)
```

**Dev container:** open the folder in VS Code and choose **Reopen in Container**; the toolchain is already in the image, so `idf.py build` works straight away. The container has no USB access set up, so flash and open the console from the host.

## 🧰 Scripts

| Script | What it does |
|---|---|
| `install_esp_idf.sh` | Installs the apt prerequisites (including `picocom`) and ESP-IDF v6.0.1 to `~/esp/esp-idf`, adds it to `~/.bashrc`, adds you to `dialout` and installs OpenOCD's udev rule for the USB-JTAG |
| `run_rebuild.sh [port]` | `idf.py build`, then flashes if the build succeeds |
| `run_flash.sh [port]` | Flashes the existing build |
| `run_terminal.sh [port]` | Serial console with `picocom` at 115200 baud |
| `run_openocd.sh` | Starts ESP-IDF's OpenOCD for the ESP32-S3 USB-JTAG: GDB on `:3333`, telnet on `:4444` |

The default port is `/dev/ttyACM0` (built-in USB Serial/JTAG). For an external UART bridge, pass the port explicitly, e.g. `./run_flash.sh /dev/ttyUSB0`.

## 🐞 Debugging

```bash
./run_openocd.sh                                                        # terminal 1
xtensa-esp32s3-elf-gdb build/ESP32_C_Template.elf -ex "target remote :3333"   # terminal 2
```

> [!TIP]
> `run_openocd.sh` explains two settings in its comments: FreeRTOS thread awareness is off, to avoid a GDB DAP race that breaks stack traces, and both cores stay under OpenOCD, because the dual-core app hangs at boot otherwise.

## 🗂️ Project layout

```
CMakeLists.txt              project definition
sdkconfig.defaults          target and config defaults
sdkconfig.defaults.esp32s3  console on the built-in USB Serial/JTAG
main/main.c                 app_main, blink task
main/espGPIO.c/.h           LED/GPIO helpers
main/CMakeLists.txt         component registration
run_*.sh                    build, flash, console, OpenOCD
install_esp_idf.sh          one-time ESP-IDF install
.devcontainer/              VS Code dev container
```

<details>
<summary><b>🔁 Starting your own project</b></summary>

- Change `project(ESP32_C_Template)` in `CMakeLists.txt` and the `BIN` name in `run_flash.sh`.
- Change the LED pins in `main/espGPIO.h` (`BLINK_GPIO_1`, `BLINK_GPIO_2`).
- Add source files to `SRCS` in `main/CMakeLists.txt`, and the IDF components they use to `REQUIRES`.
- Another ESP32 chip: `idf.py set-target <chip>`, and adjust `sdkconfig.defaults` and the OpenOCD board file in `run_openocd.sh`.

</details>

## 🔗 Related

- [STM32_C_Template](https://github.com/vim4all/STM32_C_Template): the same idea for the STM32G431 with CubeMX, CMake and OpenOCD
- [MicroPython on ESP32](https://github.com/vim4all/Lectures_MicroPython_for_ESP32): course book and lab works (in Ukrainian)

## 📝 How to cite

If the template helps your research or teaching, you can cite it. It is archived on [Zenodo](https://doi.org/10.5281/zenodo.25626044) with a DOI that always leads to the latest version:

> Pakhaliuk, B. (2026). *ESP32 C Template: an ESP-IDF v6 firmware project for the ESP32-S3* (Version 2026.12) [Computer software]. Zenodo. [https://doi.org/10.5281/zenodo.25626044](https://doi.org/10.5281/zenodo.25626044)

<details>
<summary>BibTeX</summary>

```bibtex
@software{pakhaliuk2026esp32template,
  author    = {Pakhaliuk, Bohdan},
  title     = {ESP32 C Template: an ESP-IDF v6 firmware project for the ESP32-S3},
  year      = {2026},
  version   = {2026.12},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25626044},
  url       = {https://doi.org/10.5281/zenodo.25626044}
}
```

</details>

Starting your own project from this template? Delete `CITATION.cff`: it describes the template, not your project.

## 📄 License

[MIT](LICENSE)

---

<div align="center">

*Bohdan Pakhaliuk*

</div>
