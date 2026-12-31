# Sweep RMK firmware (nRF52840 / nice!nano)

BLE split firmware for the 34-key Ferris Sweep, built with [RMK](https://github.com/rmk-rs/rmk).

- Left half = central (`central` binary)
- Right half = peripheral (`peripheral` binary)
- Board: nice!nano v2 (nRF52840, Adafruit nRF52 bootloader)

## One-time setup

```sh
rustup target add thumbv7em-none-eabihf
cargo install flip-link cargo-make cargo-binutils cargo-hex-to-uf2
rustup component add llvm-tools
brew install --cask gcc-arm-embedded   # needed for BLE pairing on nRF52
```

## Two keyboards: Sweep Choc and Sweep MX

- `keyboard_choc.toml` → `product_name = "Sweep Choc"` (default)
- `keyboard_mx.toml` → `product_name = "Sweep MX"`

Build Choc:

```sh
KEYBOARD_TOML_PATH="$PWD/keyboard_choc.toml" cargo make uf2 --release
mv rmk-central.uf2   sweep-choc-central.uf2
mv rmk-peripheral.uf2 sweep-choc-peripheral.uf2
```

Build MX:

```sh
KEYBOARD_TOML_PATH="$PWD/keyboard_mx.toml" cargo make uf2 --release
mv rmk-central.uf2   sweep-mx-central.uf2
mv rmk-peripheral.uf2 sweep-mx-peripheral.uf2
```

Plain `cargo build --release` uses `keyboard_choc.toml` (see `.cargo/config.toml`). To build MX without cargo-make:

```sh
KEYBOARD_TOML_PATH="$PWD/keyboard_mx.toml" cargo build --release --bin central --bin peripheral
```

## Flash

Put a nice!nano into bootloader mode (double-tap reset, or hold the top-left key on the left half / top-right key on the right half while plugging in USB), then copy the `.uf2` to the USB drive:

Sweep Choc:
- Left half: `sweep-choc-central.uf2`
- Right half: `sweep-choc-peripheral.uf2`

Sweep MX:
- Left half: `sweep-mx-central.uf2`
- Right half: `sweep-mx-peripheral.uf2`

Pair from the host over BLE. Use the `nav` layer for BLE profile/output control. Unplug USB after flashing for BLE operation.

## nRF52840 / nice!nano tips (from RMK docs)

- **UF2 bootloader**: the nice!nano ships with Adafruit_nRF52_Bootloader. In bootloader mode the USB drive must contain `INFO_UF2.TXT`. `memory.x` is already set for it (`FLASH` starts at `0x00001000`, length `1020K`; `RAM` starts at `0x20000008`, length `255K`). If you flash with a debug probe and no Adafruit bootloader, use `0x00000000 / 1024K` and `0x20000000 / 256K` instead.
- **DCDC**: DCDC regulators are explicitly disabled as a safe default (no LC-filter dependency). On a confirmed nice!nano/nice!nano_v2 you can enable `dcdc_reg0`/`dcdc_reg1` under `[chip.nrf52840]` for better efficiency. Keep the Adafruit bootloader at `>= 0.10.0` if using a voltage other than `3V3`.
- **Low power**: `async_matrix` and `subrating` are enabled; idle sleep is set to 60s in `[rmk]`, and both halves pull `P0_13` low via `[[split.*.output]]` to disable nice!nano's unused external 3.3V regulator. If you add LEDs powered by that regulator, remove those output entries.
- **Flashing ZMK later**: RMK reclaims the SoftDevice flash region. If ZMK misbehaves afterwards, build ZMK with the `nrf52840-nosd` snippet.

## Keymap / hardware notes

- Edit `keyboard_choc.toml` and `keyboard_mx.toml` to change the keymaps (and `vial.json` to match the layout for Vial). Keep them in sync if both boards should behave the same.
- Pins are the standard Ferris Sweep Pro Micro direct-pin wiring mapped to nice!nano GPIOs.
- Uses nice!nano v2 VDDH battery sensing. For nice!nano v1, set `board = "nice!nano"` and change both `battery_adc_pin` values to `"P0_04"` with `adc_divider_measured = 2000` / `adc_divider_total = 2806`.
- If your PCB has the swapped Q/B and P/N pin variant, swap `P0_11` and `P1_00` in both halves' `direct_pins`.
- RMK stores the keymap in flash; after changing the default keymap, either edit it live with Vial or set `clear_storage = true` under `[storage]` for one boot.
