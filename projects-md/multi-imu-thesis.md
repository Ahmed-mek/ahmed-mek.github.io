# Indoor Unmanned Vehicle Localization for Drift Reduction Using Multi-IMU Sensor Fusion

**M.Sc. thesis, Necmettin Erbakan University**, 2025 - Present

## What I did

- Designed a multi-sensor acquisition platform on an STM32H723ZG with 24 ICM-42670-P IMUs on six SPI buses and 8 MMC5633NJL magnetometers on I2C.
- Designed the platform board in KiCad with MCU, Ethernet, CAN, SD card and USB sections.
- Wrote DMA-driven acquisition that reads all 24 IMUs in 130 µs (median), inside the 625 µs period of the 1600 Hz logging mode, with zero overruns.
- Streamed CRC16-protected telemetry at 100 Hz over Ethernet with FreeRTOS and FreeRTOS-Plus-TCP; a 6.37-hour run delivered 2.29 million frames with 0 CRC errors and 0 sequence gaps.
- Developed a 20-state error-state Kalman filter that cut drift by more than 99% versus the previous filter in simulation; mean runtime 7.32 ms on a Raspberry Pi 3 (10 ms budget).
- Integrated a dual-anchor UWB PDoA reference system through an RP2040 UART bridge and measured clock drift between the STM32, Raspberry Pi Pico W and Raspberry Pi hosts.
- Traced SPI glitch spikes on the IMU buses to GPIO slew-rate and bus-clock settings and removed them.

---

*Photos and videos: see the media folder linked on the Portfolio page.*
