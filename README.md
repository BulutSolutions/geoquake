# GeoQuake

A live earthquake map for the Waveshare ESP32-S3-Touch-AMOLED-2.16. **Zoom from 1× to 32× without a microSD card.** All six map levels fit in the board’s internal flash. Live earthquake reports need Wi-Fi.

[Install in Chrome or Edge](https://bulutsolutions.github.io/geoquake/) · [Watch the 44-second walkthrough](https://github.com/BulutSolutions/geoquake/raw/main/docs/geoquake.mp4)

<img src="docs/quake.png" width="360" height="360" alt="GeoQuake emulator showing recent earthquakes around the Pacific">

*Emulator preview with sample data. The map uses Natural Earth data.*

## What it does

- Shows the latest earthquakes worldwide from the USGS live feed (the newest 100), checking every 5 to 30 minutes.
- Pinch to zoom from the whole world (1x) up to 32x in six steps, and drag to pan. The Natural Earth map is built into the firmware, so nothing is downloaded.
- A quake list with magnitude, place, depth and time; tap a dot on the map for its details.
- Sets its clock and time zone automatically from the internet. Minimum magnitude filter, sound alerts, brightness and night dimming are in Settings.
- Talks only to the USGS feed, public time servers and api.handeos.com, which tells it your time zone from your IP address (after startup, then about every 6 hours, during an earthquake refresh). That request sends only the app name and version, and you can switch it off under Settings > Clock & HUD > Time zone. No account, and the app sends nothing that identifies you or the board.

## What you need

- A Waveshare ESP32-S3-Touch-AMOLED-2.16 board.
- A USB-C cable that carries data (not a charge-only cable).

## Install

Open the browser installer at **https://bulutsolutions.github.io/geoquake/** in Chrome or Edge on a
desktop computer, connect the board over USB-C, and follow the page. The
installer also asks for your Wi-Fi details right after flashing.

> **Warning:** installing erases everything on the board: any other firmware
> and its settings, saved Wi-Fi networks, and files in its flash.
> Back up anything you want to keep before you start.

### Already running GeoQuake Lite?

This is the same standalone project under a shorter name. Version 1.0.3 already includes 32× zoom. You can keep using it. The installer may treat the new name as a fresh installation and erase your settings. Back up your data before changing firmware.

## Wi-Fi

After flashing, use **Connect to Wi-Fi** in the installer to join your network.

To change Wi-Fi later, choose **Settings > Forget Wi-Fi** on the device, then
open the installer page again and choose **Connect to Wi-Fi**.

## Build from source

The project builds with [PlatformIO](https://platformio.org/):

```bash
pio run -e geoquake_lite                         # firmware
pio run -e geoquake_lite -t buildfs              # LittleFS image from data/
```

Flash the four images at these offsets:

| Image | Offset |
| --- | --- |
| `bootloader.bin` | `0x0` |
| `partitions.bin` | `0x8000` |
| `firmware.bin` | `0x10000` |
| `littlefs.bin` | `0x410000` |

The LittleFS image contains the map pack at
`/GeoQuakeLite/tiles/core.pak`. This internal path and the PlatformIO environment name keep their original spelling for compatibility.

## Map

The map is drawn from [Natural Earth](https://www.naturalearthdata.com/) data
(public domain). The generator in `tools/tile_generator` renders the tiles and
packs the core set; use `--version 2` when packing:

```bash
python3 tools/tile_generator/pack_core_tiles.py <tiles dir> <output.pak> --version 2
```

## Credits

Built with LVGL, Arduino-ESP32, ESP-IDF, the GFX Library for Arduino,
ArduinoJson, XPowersLib, SensorLib, and improv-wifi. Fonts are subsets of
Montserrat, Bruno Ace SC, DSEG7 Classic, Orbitron, and Material Symbols.
Earthquake data comes from the USGS. See `THIRD_PARTY_NOTICES.md` and
`licenses/` for the full notices.

## License

GeoQuake is released under the MIT license. See `LICENSE`. Third-party
components keep their own licenses; see `THIRD_PARTY_NOTICES.md`.

## Contact

Bugs and ideas: GitHub Issues. Other questions: hello@handeos.com.

More apps for this board: https://handeos.com
