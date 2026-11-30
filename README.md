# awesome-lilygo-t-beam

EspHub projects and firmware examples for LILYGO T-Beam series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `lilygo/t-beam-supreme-v3-0` | LILYGO T-Beam SUPREME V3.0 | `esp32s3` | 8 MB (Quad) | Octal |

## Projects (0)

No native ESP-IDF projects yet. Arduino and UiFlow example ports are not carried in this repository; projects added here are native ESP-IDF apps that pull upstream code through FetchContent with minimal patches.

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
