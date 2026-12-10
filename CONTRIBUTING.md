# Contributing

Pad compatibility reports and profile presets are the fastest way to help.

## Compatibility reports

Use the *Device compatibility* template. State model, connection (USB/Bluetooth/dongle), Windows build and what breaks. Working models go on the verified list.

## Presets

Genre presets are welcome when they are self-explanatory: no magic sensitivity numbers, a short note per binding.

## Code

1. Branch from `main`.
2. `cmake --build build --config Release` clean, plus `ctest`.
3. One topic per PR; UI changes need a screenshot.
4. The raw input path (`src/input/raw/`) has no heap allocation per event — keep it that way.

## Commits

`input: …` · `gyro: …` · `macro: …` · `profile: …` · `ui: …` · `build: …`

## Licence

GPL-3.0.
