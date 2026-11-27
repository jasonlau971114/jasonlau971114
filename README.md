<p align="center">
  <img src="profile-banner.png" alt="Jason Lau | Hardware &amp; Software Engineer" width="1280">
</p>

I work across PCB design, embedded C/C++ firmware, and Python diagnostic tools. I like tracing a problem all the way through a device: from what I measure on the board to what the firmware reports and what the host software records.

## Engineering focus

| Hardware | Firmware | Host software |
| :--- | :--- | :--- |
| Schematics and PCB layout | Embedded C/C++ on STM32 and ESP32 | Python tools for serial telemetry |
| Sensor interfaces and power regulation | Peripheral drivers and fault handling | Frame validation and JSON logging |
| KiCad, Altium Designer, and bench bring-up | UART, I²C, SPI, CAN, and RS-485 | Diagnostic workflows and test fixtures |

## Featured demo · Sensor Telemetry Bench

A browser-based simulation that follows a sensor input through a **12-bit ADC**, applies out-of-range checks, and emits a serial telemetry frame. The Python parser validates the frame format and count range before returning a JSON record for logging or test automation.

| Simulated input | Firmware state | Example serial frame |
| :--- | :--- | :--- |
| 1.65 V | Nominal | `ADC=2048,STATUS=OK` |
| 0.15 V | Low fault | `ADC=186,STATUS=LOW` |
| 3.15 V | High fault | `ADC=3909,STATUS=HIGH` |

## How I approach bring-up

1. Check the power rails and sensor input with bench instruments.
2. Compare known input values against firmware readings and serial output.
3. Replay valid, malformed, and out-of-range frames to verify host-side diagnostics.

---

[Email me](mailto:jason.lau971114@gmail.com) · [Instagram](https://www.instagram.com/jason.lau971114/)
