# awesome-lilygo-t-beam

EspHub projects and firmware examples for LILYGO T-Beam series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `lilygo/t-beam-supreme-v3-0` | LILYGO T-Beam SUPREME V3.0 | `esp32s3` | 8 MB (Quad) | Octal |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `hello-oled` | T-Beam SUPREME V3.0 Hello OLED | `lilygo/t-beam-supreme-v3-0` | `30b54167-0b1d-4167-8725-151fa413bbf6` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```
