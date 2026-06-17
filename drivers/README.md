# Legacy Windows USB Drivers

This folder contains legacy Windows USB driver files for Arduino boards.

These are not generally required in Windows 11+, as the operating system
includes built-in support for USB CDC-ACM devices. However, they are provided
for compatibility with older versions of Windows and for certain boards that
require specific drivers.

## Contents

### Microsoft Redistributable Files

| File | Description |
|---|---|
| `dpinst-amd64.exe` | Microsoft Driver Package Installer (DPInst), 64-bit |
| `dpinst-x86.exe` | Microsoft Driver Package Installer (DPInst), 32-bit |

These executables are redistributed from the **Windows Driver Kit (WDK)** under
Microsoft's redistribution terms for WDK components. DPInst is a tool provided
by Microsoft to simplify the installation of driver packages on Windows.

Microsoft copyright notice (from embedded manifest):
> Copyright (c) Microsoft Corporation

Redistribution of DPInst is permitted under the WDK End User License Agreement. See:
https://learn.microsoft.com/en-us/windows-hardware/drivers/install/difx-guidelines

### Arduino-Generated Files

All remaining files are generated and signed by Arduino SA:

| File(s) | Description |
|---|---|
| `*.inf` | WinUSB driver descriptor for each supported board (top-level) |
| `*.cat` | Digitally signed catalog files for each supported board (top-level) |
| `prewin10/arduino_mbed.inf` | CDC-ACM driver descriptor for pre-Windows 10 hosts |
| `prewin10/arduino_mbed.cat` | Signed catalog for the pre-Windows 10 CDC-ACM driver |

> **Note:** `prewin10/arduino_mbed.inf` is derived from the Microsoft
> "Windows USB CDC ACM Setup File" template (© 2000 Microsoft Corporation)
> and has been modified by Arduino SA to support Arduino Mbed boards.

These Arduino-generated files are distributed, as part of the ArduinoCore-mbed
project, under the terms of the GNU General Public License v2 (GPLv2).

## Supported Boards

| INF file | Board |
|---|---|
| `portentah7.inf` | Arduino Portenta H7 |
| `giga.inf` | Arduino GIGA R1 WiFi |
| `niclavision.inf` | Arduino Nicla Vision |
| `nanorp2040connect.inf` | Arduino Nano RP2040 Connect |
| `mimsy.inf` | Arduino Opta |
| `prewin10/arduino_mbed.inf` | All Mbed boards (Windows < 10) |
