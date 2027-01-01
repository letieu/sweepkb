# Sweep RMK firmware (nRF52840 / nice!nano)

BLE split firmware for the 34-key Ferris Sweep, built with [RMK](https://github.com/rmk-rs/rmk).

Tracks upstream RMK `main` (`9cce06a`, the unreleased v0.10 line) because released RMK 0.9.0 does not expose mouse-key speed, acceleration, or scroll tuning. The first build fetches RMK and its pinned Embassy/nRF git dependencies, so network access is required.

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

## Flash (Linux — recommended)

Prebuilt UF2s are included in the repo root:

- Sweep Choc: `sweep-choc-central.uf2` (left), `sweep-choc-peripheral.uf2` (right)
- Sweep MX: `sweep-mx-central.uf2` (left), `sweep-mx-peripheral.uf2` (right)

Do the left and right halves **one at a time**:

1. Connect USB to the half, double-tap RESET to enter bootloader mode.
2. Find the mounted drive:
   ```sh
   lsblk -f
   # mount point is usually /media/$USER/NICENANO or /run/media/$USER/NICENANO
   ```
3. Confirm it is the UF2 bootloader:
   ```sh
   cat /media/$USER/NICENANO/INFO_UF2.TXT
   ```
4. Copy the correct file:
   ```sh
   # Left half (central)
   cp sweep-choc-central.uf2 /media/$USER/NICENANO/
   # Right half (peripheral)
   cp sweep-choc-peripheral.uf2 /media/$USER/NICENANO/
   sync
   ```
   Replace `sweep-choc-*` with `sweep-mx-*` for Sweep MX.
5. Wait until the drive disappears / the board reboots, then unplug USB.

After flashing both halves: unplug USB, turn both halves on (battery switches if fitted), then pair **`Sweep Choc`** or **`Sweep MX`** over Bluetooth.

Upgrading from the previous RMK 0.9 UF2s changes the flash storage schema, so stored keymap and BLE bonds are reset on first boot. Remove the old keyboard from the host's Bluetooth list and pair again.

### Reflashing after an old RMK keymap

RMK stores the keymap in flash, and the stored keymap takes priority over the keymap compiled into a new firmware. If a reflash still shows the old layout, flash the matching clear-layout UF2 once, let it boot, then flash the normal central UF2 again:

```sh
# MX example (use sweep-choc-clear-layout.uf2 for Choc):
cp sweep-mx-clear-layout.uf2 /media/$USER/NICENANO/ && sync
# after reboot, re-enter bootloader, then:
cp sweep-mx-central.uf2 /media/$USER/NICENANO/ && sync
```

`clear_layout` resets the keymap/layout but preserves BLE pairings. Do not leave the clear-layout firmware on permanently (it resets the layout on every boot).

### macOS note

The old nice!nano bootloader (`0.6.0`) exposes a UF2 drive that macOS 26 (FSKit) mounts **read-only**, so Finder/`cp` fails with `Read-only file system`. Use the Linux steps above, or a computer with older macOS/Linux.

Do **not** flash RMK over the old bootloader's serial DFU port: while the pre-flashed SoftDevice exists, that path writes the app at `0x26000` instead of RMK's `0x1000` link address and the firmware will not boot. UF2 writes at `0x1000` and is the correct path.

Pair from the host over BLE. Use the `nav` layer for BLE profile/output control. Unplug USB after flashing for BLE operation.

## Miryoku keymap (converted from `../cornix-miryoku`)

Both `keyboard_choc.toml` and `keyboard_mx.toml` use the full 34-key Miryoku core from `../cornix-miryoku/config/includes/miryoku_keys.h`:

- **Layers (0–7):** `BASE`, `EXTRA`, `TAP`, `NAV`, `MOUSE`, `NUM`, `SYM`, `FUN`
- **Thumbs:** left outer = `Space` / hold `NAV` (3); left inner = `Esc` / hold `MOUSE` (4); right inner = `Enter` / hold `SYM` (6); right outer = `Backspace` / hold `NUM` (5)
- **Home-row mods:** `A`=LCtrl, `S`=LAlt, `D`=LGui, `F`=LShift, `J`=LShift, `K`=LGui, `L`=LAlt, `;`=LCtrl; `X`/`.` hold RAlt. Timings match the ZMK config: 280ms hold, 175ms quick-tap, 150ms prior-idle flow tap, unilateral tap using the L/R hand markers in `layout.map`.
- **Thumb layer-taps:** `THUMB` profile — 200ms hold, 150ms quick-tap, 150ms prior-idle.
- **Base combos:** `J+K` = `[`, `K+L` = `]` (30ms timeout, 80ms prior-idle, base layer only).
- **NAV layer:** Q = Bootloader; W/E/R = `TO(TAP/EXTRA/BASE)`; clipboard/navigation, browser back/forward on `G`/`B`, `Semicolon` = tap `Delete` / hold `FUN`.
- **NUM / SYM / FUN:** Miryoku number, symbol, and function layers as in `miryoku_keys.h`; `FUN` is reached with `NAV + hold Semicolon`.

Sweep-specific adjustments (the Cornix outer columns/LEDs/encoders do not exist on a 34-key Sweep):

- Cornix-only encoders, `ind_bat`/`ind_con` LEDs, and outer-column extras are omitted.
- The Cornix outer-column Bluetooth keys are placed on free `FUN` cells: `Y`=BT0 (`User0`), `H`=BT1 (`User1`), `N`=BT2 (`User2`), right-inner thumb=next profile (`User3`), right-outer thumb=clear bond (`User5`), `,`=USB/BLE switch (`User6`), `/`=clear split peer (`User7`).
- Mouse layer actions match the previous ZMK feel via upstream RMK `main` (`v0.10`-track): `[behavior.mouse_key]` sets a 200 ms linear ramp to 2400 counts/s and constant 40 detents/s scroll.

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
