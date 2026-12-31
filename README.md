# Alborz-Meter-Tool

An open-source Android (Kotlin) controller and diagnostic tool for **ST25DV (ISO 15693 / NfcV)** based smart water meter and valve control boards.

## Overview

While STMicroelectronics provides reference projects such as `SmarTagLib` and `STNFCSensor_Android`, they primarily target environmental sensor logging with NDEF offsets. **Alborz-Meter-Tool** provides a clean, reusable Kotlin implementation for custom 4-byte block memory protocols used in utility valve and meter controller boards.

## Features

- Direct block-level memory read/write over ST25DV (`NfcV`) interface
- Byte-range mapping over 4-byte NFC memory blocks (no NDEF header overhead)
- Command serialization and execution:
  - `0x0A` — Open Valve (`0x1A`) / Close Valve (`0x1B`)
  - `0x0B` — Set Water Volume (32-bit little-endian value)
  - `0x0C` — Set Time (hour, minute, second, year, month, day)
  - `0x0D` — Setup Server parameters
  - `0x0E` — Set Device Number (16-bit)
  - `0xFF` — Debug Telemetry Frame (number, server status, water volume, valve state, voltage, connection, signal, time, version)
- Three-tab UI: **Debug**, **Command**, and **Setting**
- Built-in Hex TX/RX Logger with Android Share / Copy support for remote hardware-in-the-loop debugging
- Modular architecture separating NFC I/O (`SmarTagIO`), protocol serialization, and UI

## Tech Stack

- **Language:** Kotlin
- **Platform:** Android (Gradle Kotlin DSL)
- **NFC Hardware:** STMicroelectronics ST25DV (ISO 15693 / NfcV)
- **Reference:** STMicroelectronics `STNFCSensor_Android` / `SmarTagLib` (BSD-licensed components)

## Project Structure

```text
Alborz-Meter-Tool/
├── app/                   # Android UI, ViewModels, Debug Logger, Share feature
├── SmarTagLib/            # NFC memory I/O abstraction (SmarTagIO, block read/write)
├── build.gradle.kts
└── settings.gradle.kts
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Ali-PRGW/Alborz-Meter-Tool.git
   ```
2. Open the project in **Android Studio**.
3. Sync Gradle and build the debug APK:
   ```bash
   ./gradlew assembleDebug
   ```
4. Install on an NFC-enabled Android device and tap against an ST25DV tag/board.

## Remote Debugging Workflow

Because the hardware board may not always be physically available to the developer, the app includes a dedicated **Debug** tab that records:
- Timestamp
- Event type / command
- TX hex bytes
- RX hex bytes
- Error details

Logs can be exported or shared directly via Android's share sheet for remote analysis.

## License

This project is licensed under the **BSD 3-Clause License** — see the [LICENSE](LICENSE) file for details.

Portions of the NFC memory abstraction are compatible with or derived from STMicroelectronics BSD-licensed reference code; original ST copyright notices are preserved where applicable.
