# Scream Machine - Shopping List

## Phase 1: Core System

### Required

| Item | Model | Approx Price | Link |
|------|-------|--------------|------|
| **Raspberry Pi 4** | 4GB RAM recommended | $55 | [Adafruit](https://www.adafruit.com/product/4296) / [PiShop](https://www.pishop.us/product/raspberry-pi-4-model-b-4gb/) |
| **MicroSD Card** | 32GB+ Class 10/A1 | $10-12 | [Amazon - SanDisk 32GB](https://www.amazon.com/dp/B08GY9NYRM) |
| **Pi 4 Power Supply** | Official 5.1V 3A USB-C | $8 | [Adafruit](https://www.adafruit.com/product/4298) |
| **USB Measurement Mic** | Dayton Audio UMM-6 | $25-30 | [Amazon](https://www.amazon.com/dp/B00ADR2B84) / [Parts Express](https://www.parts-express.com/Dayton-Audio-UMM-6-USB-Measurement-Microphone-390-808) |

**Subtotal: ~$98-105**

### LCD Display Options

Pick one:

| Item | Resolution | Interface | Price | Link |
|------|------------|-----------|-------|------|
| **Waveshare 3.5" TFT** | 480x320 | SPI GPIO | $20 | [Amazon](https://www.amazon.com/dp/B07WQW6H9S) / [Waveshare](https://www.waveshare.com/3.5inch-rpi-lcd-a.htm) |
| **Waveshare 5" HDMI** ⭐ | 800x480 | HDMI | $35 | [Amazon](https://www.amazon.com/dp/B0BWJHK4M6) / [Waveshare](https://www.waveshare.com/5inch-hdmi-lcd-h.htm) |
| **Pimoroni HyperPixel 4.0** | 800x480 | DPI | $50 | [Pimoroni](https://shop.pimoroni.com/products/hyperpixel-4) / [Adafruit](https://www.adafruit.com/product/4369) |
| **Generic 7" HDMI** | 1024x600 | HDMI | $45-60 | [Amazon](https://www.amazon.com/dp/B07WQW6H9S) |

**Recommendation:** Start with the **Waveshare 5" HDMI** — plug and play, good size for scores, ~$35.

### Nice to Have (Phase 1)

| Item | Purpose | Price | Link |
|------|---------|-------|------|
| Pi 4 Case (with fan) | Keep it cool | $10-15 | [Argon NEO](https://www.amazon.com/dp/B07WP8WC3V) / [Flirc](https://www.amazon.com/dp/B07WG4DW52) |
| Mic stand/mount | Position the mic | $10-20 | [Amazon - Desktop Stand](https://www.amazon.com/dp/B07CN2C93T) |
| USB extension cable | Flexibility | $6 | [Amazon - 6ft](https://www.amazon.com/dp/B00NH12O5I) |
| HDMI to Micro-HDMI cable | Connect display to Pi 4 | $8 | [Amazon](https://www.amazon.com/dp/B07TTKD38N) / [Adafruit](https://www.adafruit.com/product/2775) |

---

## Phase 1 Total Estimate

| Category | Cost |
|----------|------|
| Core (Pi + SD + PSU + Mic) | ~$100 |
| Display (5" HDMI) | ~$35 |
| Nice to have | ~$25 |
| **Total** | **~$135-160** |

---

## Where to Buy

- **Adafruit** - Great for Pi stuff, ships fast, good docs
- **PiShop.us** - Pi specialists, often has stock
- **Amazon** - Convenient, watch for sketchy sellers
- **Parts Express** - Audio gear (Dayton mic)
- **Waveshare** - Direct or via Amazon for displays

## Notes

- Pi 4 stock varies wildly. Check [rpilocator.com](https://rpilocator.com/) if out of stock.
- The Dayton UMM-6 comes with calibration file — we can use this for accurate dB SPL readings.
- Get a quality SD card (SanDisk, Samsung) — cheap ones corrupt and cause weird Nerves issues.

---

*Order placed? Update this doc with what you actually got.*
