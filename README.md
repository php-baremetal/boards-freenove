# boards-freenove

The board files of the Freenove ESP32-S3 WROOM Board Lite for php-baremetal: chip, PSRAM, flash, console and the
on-board peripherals (Wi-Fi, LED) with their pins. It is a board package (Composer type `bm-boards`): it holds
board files only, and the esp32 SDK reads them from `boards/esp32/` once the package is installed in the project.

## Install

```bash
composer require php-baremetal/boards-freenove
```

`phpbm init` adds it by itself when you pick one of its boards. Then name the board in `composer.json`:

```json
"extra": {
    "baremetal": {
        "sdk": "esp32@^2.0",
        "board": "freenove-esp32-s3-wroom-lite-n16r8",
        "runtime": "init-loop",
        "storage": "embedded"
    }
}
```

The package requires nothing: not the SDK, not the drivers. The SDK checks every board against its chips when it
loads them. The driver of the LED block is a separate package, listed per board in the documentation; `phpbm init`
proposes it.

## Boards

| Board id | Product | Chip |
| --- | --- | --- |
| `freenove-esp32-s3-wroom-lite-n16r8` | Freenove ESP32-S3 WROOM Board Lite (N16R8) | ESP32-S3 |
| `freenove-esp32-s3-wroom-lite-n16r16` | Freenove ESP32-S3 WROOM Board Lite (N16R16) | ESP32-S3 |

`boards/catalog.json` gives, for each board, the Freenove documentation page (`docs`) and a product photo
(`photo`), both online URLs, grouped by SDK. The package registry site uses it to link and show the boards; the
build does not read it. The photos are in `assets/`.

## Documentation

- [Overview](docs/overview.md)
- One page per board, with its blocks and the driver packages they need:
  [ESP32-S3 WROOM Board Lite (N16R8)](docs/boards/freenove-esp32-s3-wroom-lite-n16r8.md),
  [ESP32-S3 WROOM Board Lite (N16R16)](docs/boards/freenove-esp32-s3-wroom-lite-n16r16.md)

## License

MIT. The board photos in `assets/` are cropped from Freenove's own photo, © Freenove, under
[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/): see [assets/README.md](assets/README.md).
