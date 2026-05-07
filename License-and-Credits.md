# License and Credits

## License

AmbiSense is released under the **MIT License**. See [LICENSE](https://github.com/Techposts/AmbiSense/blob/main/LICENSE) for the full text.

You can:
- Use it for personal or commercial projects.
- Modify it.
- Redistribute it.
- Fork it.

You must:
- Include the original copyright notice and license text in copies / substantial portions.

You can't:
- Hold the authors liable for damages.

## Maintainer

**Ravi Singh** ([@Techposts](https://github.com/Techposts)) — design, firmware, web UI, hardware bring-up.

## Third-party software

The firmware builds on:

- **[ESP-IDF](https://github.com/espressif/esp-idf)** v5.5.2 — Apache 2.0
- **[FreeRTOS](https://www.freertos.org/)** — MIT (bundled with ESP-IDF)
- **[esp_http_server](https://github.com/espressif/esp-idf/tree/master/components/esp_http_server)** — Apache 2.0
- **[cJSON](https://github.com/DaveGamble/cJSON)** — MIT
- **[led_strip](https://components.espressif.com/components/espressif/led_strip)** — Espressif managed component, Apache 2.0
- **[espressif/mdns](https://components.espressif.com/components/espressif/mdns)** — Apache 2.0

The web UI:

- **[Preact](https://preactjs.com/)** — MIT
- **[Vite](https://vitejs.dev/)** — MIT
- **[vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile)** — MIT

Tooling:

- **[esptool.py](https://github.com/espressif/esptool)** — GPL-2.0
- **[Claude Design](https://www.anthropic.com)** — generated the v6 UI design tokens and screen layouts that the Preact components are faithful ports of.

## Hardware credits

- **[ESP32-C3 SuperMini](https://www.espressif.com/en/products/socs/esp32-c3)** — Espressif Systems.
- **[HiLink LD2450](https://www.hlktech.net/)** — HiLink Technology Co., Ltd.
- **WS2812 / SK6812** — Worldsemi.

## Acknowledgements

The dual-device architecture in v6.0 owed a lot to discussions with users running v5 multi-device installs and feeding back what worked and what didn't on real stairs. The decision to drop dual-device in v6.x came directly from those install reports — without that bench feedback, we'd still be tuning ESP-NOW timeouts.

The v5 → v6 architectural rewrite owes thanks to the ESP-IDF v5 documentation team for the partition / OTA / NVS / esp_http_server tutorials that made the boot pipeline tractable.

## Reporting issues

[GitHub Issues](https://github.com/Techposts/AmbiSense/issues) — bugs, feature requests, install help, anything.

## Contributing

PRs welcome. Open against the `v6-idf-rewrite` branch (the v6.x development line). For larger changes, open an issue first to discuss approach before sinking time into code. See [`docs/V6-ARCHITECTURE.md`](https://github.com/Techposts/AmbiSense/blob/v6-idf-rewrite/docs/V6-ARCHITECTURE.md) for the locked architectural decisions before proposing structural changes.

Code style: conventional-commits format for commit messages (`feat:`, `fix:`, `refactor:`, etc.), max 72 chars on the subject line.
