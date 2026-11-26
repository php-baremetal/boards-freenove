---
eyebrow: 'boards-freenove · ESP32-S3'
lede:    'The Freenove ESP32-S3 WROOM Board Lite with the N16R16V module (16 MB flash, 16 MB octal PSRAM at 1.8 V): Wi-Fi and one WS2812 LED.'
see_also:
  - { href: '../overview.md', meta: 'Overview' }
  - { href: 'https://docs.freenove.com/projects/fnk0099/en/latest/', meta: 'Freenove', label: 'Freenove ESP32-S3 WROOM Board Lite docs' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md', meta: 'SDK', label: 'Board files' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md', meta: 'SDK', label: 'Board overrides' }
prev: { label: 'Freenove ESP32-S3 WROOM Board Lite (N16R8)', href: './freenove-esp32-s3-wroom-lite-n16r8.md' }
next: { label: 'No next page', href: '#' }
---

# Freenove ESP32-S3 WROOM Board Lite (N16R16)

Board id `freenove-esp32-s3-wroom-lite-n16r16`, file `boards/esp32/freenove-esp32-s3-wroom-lite-n16r16.json`. Freenove documents the board (product code FNK0099) at
[docs.freenove.com](https://docs.freenove.com/projects/fnk0099/en/latest/).

| Property | Value |
| --- | --- |
| Chip | ESP32-S3 (`esp32s3`), module ESP32-S3-WROOM-1-N16R16V |
| PSRAM | octal |
| Flash | 16 MB |
| Console | `usb-jtag` |

## Blocks

| Block | Type | Keys | Handled by | Notes |
| --- | --- | --- | --- | --- |
| `network` | `wifi` | none | the SDK + [ext-wifi](package:php-baremetal/ext-wifi) | The script connects with ext-wifi. |
| `led` | `ws2812` | pin 48, order `grb` | [led-ws2812](package:php-baremetal/led-ws2812) | One on-board LED. |

Pins are GPIO numbers. The keys are described in
[Board files](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md); a project changes them with
[board overrides](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md).

## Use it in a project

<!-- @code-block language="bash" label="in the project folder" -->
```bash
composer require php-baremetal/boards-freenove
composer require php-baremetal/ext-wifi php-baremetal/led-ws2812   # the blocks you use
```
<!-- @endcode-block -->

<!-- @code-block language="json" label="composer.json, extra.baremetal" -->
```json
{
  "sdk": "esp32@^2.0",
  "board": "freenove-esp32-s3-wroom-lite-n16r16",
  "runtime": "init-loop",
  "storage": "embedded"
}
```
<!-- @endcode-block -->

Install only the drivers of the blocks the program uses: a block without its driver is left alone.

## Notes

- The on-board LED is a single WS2812 in GRB order on GPIO 48: `Ws2812::onboard()` uses it.
- The console is the chip's native USB port (USB-Serial-JTAG).
- The module has 16 MB of 1.8 V octal PSRAM; the firmware reads the PSRAM size and the voltage from the module, so the file is the same as the N16R8 one apart from the name. This variant has not been run on hardware yet; the N16R8 one has ([freenove-esp32-s3-wroom-lite-n16r8](./freenove-esp32-s3-wroom-lite-n16r8.md)).
