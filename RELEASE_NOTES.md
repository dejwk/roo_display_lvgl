# roo_display_lvgl 1.0.1

- Moved LVGL display flushes to a dedicated worker thread and added DMA-capable draw buffers on ESP32.
- Fixed RGB565 byte swapping to match the display’s byte order, using LVGL’s swapped format when enabled.
- Added Arduino and PlatformIO package metadata and fixed Arduino dependency discovery.
- Fixed ESP32 emulator builds by using LVGL’s built-in configuration defaults. Updated host build profiles and centralized AddressSanitizer configuration.
- Updated `roo_display` to 3.5.0, `roo_testing` to 2.7.1, and `rules_cc` to 0.2.25. Pinned Bazel to 9.2.0.

---
