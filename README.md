# Phosphor OS v5 - OC / UC / UV, Extended LCD Telemetry, Block Fireworks & Full Device Control for Canaan Avalon Nano 3S

<p align="center">
  <a href="https://ko-fi.com/neuragrowth">
    <img src="https://img.shields.io/badge/Support%20on%20Ko--fi-NeuraGrowth-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/Hardware-Avalon%20Nano%203S-1e88e5?style=for-the-badge" alt="Avalon Nano 3S" />
  &nbsp;
  <img src="https://img.shields.io/badge/Release-v5-2e7d32?style=for-the-badge" alt="Release v5" />
</p>

> Custom `app_ubi` firmware build for **Canaan Avalon Nano 3S** based on **Phosphor OS**. Adds an 8-mode hardware-aligned UC / UV / Eff OC / OC tuning switch, full RGB LED effect and real brightness scaling, 30-day filter counter with Web UI reset, Web UI Reboot and Power Off with proper `Goodbye` / `Night Mode` / `Mining Start` LCD icon triggers, 3 new live 240x240 round LCD telemetry screens (Power Bus, 12x A3197S Core Temps, and Live W/V/A Power Chart), plus a special animated **BLOCK FOUND!** fireworks screen that activates when a solo block is found.
>
> **Full Avalon Family app compatibility:** Initial setup on a new miner, Bluetooth/Wi-Fi pairing, and regular control through the official **Avalon Family** mobile app remain unchanged and continue to work normally.

*(Polska wersja opisu znajduje się poniżej / Polish description below.)*

---

## 6-Screen 240x240 Round LCD Rotation (+ Event-Only Block Fireworks Screen)

<p align="center">
  <img src="images/lcd_screens_v4.png" width="100%" alt="Phosphor OS v5 - 6-Screen 240x240 Round LCD Rotation" />
</p>

Short-pressing the front touch button cycles through all 6 normal screens:

| # | Screen | `show_id` | Description |
| :-: | :--- | :-: | :--- |
| **1** | **Main Dashboard** | `1` | Phosphor OS main screen (date, mode, time, DC Power, Hashrate, ASIC Max °C, Fan %, Stratum, IP, segmented ring) |
| **2** | **Power Bus Telemetry** | `25` | Active mode & preset (`HIGH \| EFF OC`), large DC Watts (`32 px`), symmetric `VBUS (V)` & `IBUS (A)`, `Vcore (mV) \| J/TH`, `FAN % \| Max °C` |
| **3** | **12x A3197S Cores** | `26` | Live PLL `MHz` & `Vcore`, symmetric 3x4 grid of all 12 ASIC chip temperatures from `g_pvt_temp` (green `<75°C`, amber `75-81°C`, red `>=82°C`), `Min / Avg / Max °C`, and `TH/s` |
| **4** | **Power Live Chart** | `27` | Real-time 48-second 3-series LVGL `lv_chart` (`176x104 px`): **Watts** (`#F3A965`, 0-150 W), **Volts** (`#8DC5FF`, 20-30 V), and **Amps** (`#9AEF9E`, 0-6 A), with live numeric values and `TH/s \| °C` footer |
| **5** | **Digital Clock** | `2` | Phosphor OS digital clock with 60-second perimeter tick ring, weekday, seconds badge and date |
| **6** | **Logo / Wallpaper** | `3` | Built-in logo (`logo_b.png`) or custom wallpaper uploaded via the official Avalon Family app |
| *Event* | **BLOCK FOUND! Fireworks** | `21` *(event-only)* | Animated 8-spark 4-color fireworks screen (`BLOCK / FOUND! / SOLO MINING WIN!`) that only activates when `Found Blocks` increments (or via the **Test Block** button in the **Diagnostics** tab). Not part of the regular button rotation; tap the front button to return to normal screens. |

### Event-Only `BLOCK FOUND!` Fireworks Screen

<p align="center">
  <img src="images/lcd_block_found.png" width="100%" alt="Phosphor OS v5 - Event-Only BLOCK FOUND! Fireworks Screen" />
</p>

---

## Redesigned System Status Icons (Animated Perimeter Ring)

All 12 system, startup, network, and alert screens (`assets_lcd/screen_pic/*.png`) have been redesigned in a dark style with a color-coded animated perimeter ring (green for active/ready states, cyan for system/setup states, amber for warnings and maintenance alerts):

<p align="center">
  <img src="images/lcd_system_icons.png" width="100%" alt="Phosphor OS - Custom System Status Icons with Animated Perimeter Ring" />
</p>

- **Status & Lifecycle**: `Welcome` (`hi.png`), `Goodbye` (`bye.png`), `Mining Start` (`9.png`), `App Connected` (`8.png`), `Night Mode` (`7.png`), `Network Setup` (`2.png`)
- **Diagnostics & Alerts**: `Check Wi-Fi` (`4.png`), `Check Pool` (`3.png`), `No USB Device` (`no_usb.png`), `Power Adapter` (`6.png`), `Cooling Down` (`5.png`), `Clean Filter` (`filter.png`)

---

## Web Dashboard & Tabs

### Overview (Telemetry, Live Charts, 8-Mode Tuning + OC Disclaimer, Cooling, Full RGB LED, Filter & Power Controls)
<p align="center">
  <img src="images/webui_overview.png" width="100%" alt="Phosphor OS v5 Web UI - Overview Tab" />
</p>

### ASICs, Diagnostics & Pools Tabs
<p align="center">
  <img src="images/webui_asics.png" width="49%" alt="Phosphor OS Web UI - ASICs Tab (12x A3197S)" />
  &nbsp;
  <img src="images/webui_diagnostics.png" width="49%" alt="Phosphor OS Web UI - Diagnostics Tab (with Test Block)" />
</p>
<p align="center">
  <img src="images/webui_pools.png" width="70%" alt="Phosphor OS Web UI - Pools Tab" />
</p>

---

## Downloads (Firmware v5 & Official Flashing Tools)

| File | Description | Size | SHA-256 / Info |
| :--- | :--- | ---: | :--- |
| [`firmware/Phosphor_OS_Nano3S_OC_v5.kdimg`](https://github.com/RobSwierk/PhosphorOS/raw/main/firmware/Phosphor_OS_Nano3S_OC_v5.kdimg) | **Firmware v5** (`app_ubi` only, `0x04200000`) | 4.69 MB | `B065F83AE0F8A124AF9EC7141E52E77EFB4E0EC9B3B358A3D5BD5802E424B29E` |
| [`tools/AvalonHomeSeriesFirmwareUpgradeTool-windows-v2.2.1-0-gc3a400c-c137.zip`](https://github.com/RobSwierk/PhosphorOS/raw/main/tools/AvalonHomeSeriesFirmwareUpgradeTool-windows-v2.2.1-0-gc3a400c-c137.zip) | **Original Canaan Avalon Home Series Firmware Upgrade Tool (Windows v2.2.1)** | 50.19 MB | Official Windows flasher |
| [`tools/flash_linux.sh`](tools/flash_linux.sh) | **Linux CLI Flasher Script** (`x86_64` / `arm64`, uses official [`kendryte/k230_flash`](https://github.com/kendryte/k230_flash/releases)) | 2 KB | Linux CLI + [`k230_burning_tool`](https://github.com/kendryte/k230_burning_tool/releases) GUI |

Because `Phosphor_OS_Nano3S_OC_v5.kdimg` contains **only the `app_ubi` partition** (1 partition, same as base Phosphor OS), flashing it preserves your `data_ubi`, factory ASIC calibration, Wi-Fi/LAN configuration, pools, `rootfs_ubi`, Linux kernel, and bootloader.

---

## What's New in v5 (from Hardware Testing of v4)

1. **Fixed LED Brightness Slider**: `mm_miner` (`led_colorset` / `led_inner_colorset`) writes raw 24-bit RGB directly to WS2812 without applying the brightness parameter. v5 scales the RGB channels by `brightness / 100` in the Web UI before sending `ledset`, so the 10-100% brightness slider visibly dims/brightens the LEDs.
2. **Clean Device Card (Custom Logo via Official App)**: `cg_miner` (`http_post_file_handler`) uses a fixed 128-byte stack command buffer on `POST /usrdata`, making Web UI image upload unreliable. Web UI logo upload was removed in favor of the official **Avalon Family** app, which uploads custom Screen 6 wallpapers via the native binary protocol.
3. **Fixed Filter Percentage & 30-Day Clean Filter Alert**: `cg_miner` reports `Filter[<minutes>]` only in `litestats` (not `estats`), which caused `Filter N/A` in base Phosphor OS. v5 queries `litestats` to show remaining filter life (`Filter: XX%`) with a working **Reset Filter** button (`ascset|0,filter-clean,1`), and lowers the `CLEAN FILTER` (`filter.png`) alert threshold in `mm_miner` (`filtermesh_update @ 0x3b0d2`) from 83.3 days (`120,000 min`) to **30 days** (`43,200 min` / `720 h`).
4. **Fixed `Goodbye` (`bye.png`), `Night Mode` (`7.png`) & `Mining Start` (`9.png`) LCD Icons (2.5-3.0 s)**: Added a lightweight trigger hook in `mm_miner` (`updata_lcd_data` -> `hook_lcd_poll`). **Power Off** displays `GOODBYE` (`bye.png`) for **2.5 s** before running `sync && poweroff`, **Night mode** displays `NIGHT MODE` (`7.png`) for **2.5 s** before blanking the backlight, and **Mining Start** (`9.png`) now displays automatically for **~2.8 s** when hashing starts after boot before returning to the Main Dashboard.
5. **New Event-Only `BLOCK FOUND!` Fireworks Screen**: Activates automatically when `Found Blocks` increases in `cg_miner` `summary` (polled every 15 s), or on demand via the **Test Block** button in the **Diagnostics** tab.

---

## What's Included in v5

### 1. 8-Mode Tuning Switch (`UC / UV / Eff OC / OC`)
Disassembly of `power_set_vol` (`0x0004c0b6`) in `mm_miner` showed that the onboard VRM DAC works in exact **26 mV** hardware steps around `3600 mV` (`step = (V - 3600) / 26`). All voltage offsets are aligned to multiples of `26 mV`:

| Conf Value | Button | PLL Offset | Vcore Offset (DAC Steps) | Power Cap Offset | Purpose |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `oc 1` | **UC -2** | `-40 MHz` | `-52 mV` (`-2` steps) | `-12 W` | Ultra-cool / quiet low-power operation |
| `oc 2` | **UC -1** | `-20 MHz` | `-26 mV` (`-1` step) | `-6 W` | Mild underclock + undervolt |
| `oc 3` | **UV** | `0 MHz` | `-26 mV` (`-1` step) | `-3 W` | Pure undervolt at factory clocks (better J/TH) |
| *(none)* | **Stock** | `0 MHz` | `0 mV` (`0` steps) | `0 W` | Factory Phosphor OS calibration |
| `oc 4` | **Eff OC** | `+20 MHz` | `-26 mV` (`-1` step) | `+4 W` | **Efficiency OC** - sweet spot for `HIGH` under 140 W USB-PD |
| `oc 5` | **OC +1** | `+20 MHz` | `+26 mV` (`+1` step) | `+7 W` | Mild overclock |
| `oc 6` | **OC +2** | `+35 MHz` | `+52 mV` (`+2` steps) | `+10 W` | Medium overclock (best on `LOW` / `MED` or well-cooled `HIGH`) |
| `oc 7` | **OC +3** | `+50 MHz` | `+78 mV` (`+3` steps) | `+12 W` | Maximum preset (watch ASIC temps and 140 W PD limit) |

**Hard-coded safety clamps in `mm_miner`:**
- Power limit: `45 W - 145 W`, Core voltage (`Vcore`): `3200 mV - 3750 mV`, PLL frequency: `120 MHz - 520 MHz`
- Factory thermal protection (`100%` fan by `90 °C`) remains active.

### 2. Full RGB LED Control (Effect, Color & Working Brightness)
- Direct Web UI control over `ascset|0,ledset,<effect>-<brightness>-50-<R>-<G>-<B>`:
  - **Effects**: `Solid` (`1`), `Flash` (`2`), `Breath` (`3`), `Rainbow` (`4`), `Off` (`0`)
  - Full 24-bit RGB color picker and working 10-100% brightness slider (scales RGB values directly for WS2812).

### 3. Screen 6 Logo / Wallpaper
- Screen 6 displays the built-in logo (`logo_b.png`) by default. To set your own custom wallpaper, use the official **Avalon Family** app (native binary upload).

### 4. Power Management (Reboot & Power Off)
- **Reboot** (`ascset|0,reboot,0`) and **Power Off** (displays `GOODBYE` icon for 2.5 s, then runs `sync && poweroff`) buttons in the **Device** card with confirmation prompts for safe shutdown without corrupting UBIFS.

### 5. Official Avalon Family App Compatibility
- First-time setup on a fresh miner, Bluetooth/Wi-Fi pairing, and regular operation through the official **Avalon Family** app are completely unchanged and continue to work alongside the Web UI.

---

## Full Changelog vs. Stock Canaan Firmware (`2025061101_4ba23e3`)

This build is based on the latest official **Avalon Nano 3S stock firmware (`2025061101_4ba23e3`)** with the **Phosphor OS** base layer and **v5** extensions. Only the `app_ubi` partition is modified (`mm_miner`, `cg_miner`, Web UI HTML, and `assets_lcd`). `rootfs_ubi`, `data_ubi`, kernel, bootloader, and factory ASIC calibration remain untouched.

| Subsystem | Modified Files / Functions | What Changed vs. Stock `2025061101_4ba23e3` |
| :--- | :--- | :--- |
| **USB-PD & Power Supply** | `mm_miner`: `power_is_valid`, `is_power_i2c_ok`, `get_pd_max_mode`, `pd_init`, `pd_get_max_power`, `power_primary_polling`, `hashrate_calibration` | Removes strict OEM power-adapter lockout and PD I2C check (`power_is_valid` -> `1`, `is_power_i2c_ok` -> `1`) and unlocks `HIGH` mode (`get_pd_max_mode` -> `2`) so third-party 140 W+ USB-PD 3.1 EPR or 28 V DC power supplies can run all modes without false *Unsupported Adapter* lockouts. *(Note: you are responsible for using a PSU rated for the selected power level, at least 140 W for `HIGH` / OC.)* |
| **OC / UC / UV Tuning** | `mm_miner`: `cali_param_get` (`0x3b9e0`), `Block A` | Adds 8-mode live tuning (`UC -2`, `UC -1`, `UV`, `Stock`, `Eff OC`, `OC +1..+3`) aligned to exact **26 mV** hardware VRM DAC steps, saved in `/data/userdata/phosphor-oc.conf`, with hard safety clamps (`45-145 W`, `3200-3750 mV`, `120-520 MHz`). |
| **Cooling & Fan Curve** | `mm_miner`: `misc_thread` (`0x3b148`) | Adds custom Auto temperature target (`50-85 °C`) and 5-point manual PWM fan curve saved in `/data/userdata/phosphor-cooling.conf`, while keeping factory thermal protection (`100%` fan by `90 °C`), plus live `/run/phosphor-lcd-telemetry` (`LCDV2`) export. |
| **240x240 Round LCD UI** | `mm_miner`: `lcd_screen_info_init`, `lcd_screen_watch_init`, `lcd_screen_img_init`, `lcd_regular_show_switch`, `lcd_hardware_update`, `get_screen_index`, `lcd_switch_screen`, `updata_lcd_data`, `Block B`, `Block C` | Replaces stock main and watch screens with Phosphor OS vector Main Dashboard and 60-tick Digital Clock; adds 3 new live screens (Power Bus, 12x A3197S Core Temps, 48 s W/V/A `lv_chart`) in a 6-screen button rotation; adds event-only animated `BLOCK FOUND!` fireworks screen (`ui_idx=21`) and `/run/p_*` triggers for `Goodbye` and `Night Mode`; replaces all 12 system/alert icons (`assets_lcd/screen_pic/*.png`) with dark icons featuring a color-coded animated perimeter ring. |
| **Web Dashboard & Controls** | `dashboard.html`, `cgpools.html`, `cg_miner` (`http_post_file_handler`) | 4-tab Web UI (`Overview`, `Pools`, `ASICs`, `Diagnostics`) with 120-sample live charts, 8-mode Tuning card + OC warning, fan curve editor, full RGB LED control with working brightness scaling, 30-day filter % & Reset Filter, Reboot / Power Off with `Goodbye` icon, `Night mode` icon preview, and `Test Block` button in `Diagnostics`. |
| **Avalon Family App** | Unchanged | First-time onboarding, Bluetooth/Wi-Fi pairing, and regular mobile app control work identically to stock firmware. |

---

## Technical Architecture

Built from the base Phosphor OS `app_ubi` image using a two-pass **RISC-V64 macro-assembler** in [`scripts/build_phosphor_oc_v5.py`](scripts/build_phosphor_oc_v5.py) and exact-size **UBIFS in-place deflate recompression** in [`scripts/test_exact_deflate.py`](scripts/test_exact_deflate.py):

- **Block A (`0x00607900-0x00607f6c`, `bno=478`)**: `phosphor_apply_oc`, LCD rotation/dispatch hooks, `read_lcdv2`, `make_lbl`, OC/UC offset table, fireworks burst vectors/colors, and rodata strings (`"STATUS=S,"` at `0x006078a8` preserved untouched).
- **Block B (`0x000cf000-0x000d0000`, `bno=191`)**: Placed inside the unused LVGL `lv_spangroup` widget (`lv_draw_span`) in `.text`; contains `init_power_screen`, `update_power_screen`, `init_cores_screen`, `update_cores_screen`, `init_chart_screen`, `update_chart_screen`, `init_block_screen`, and `anim_block_screen` (120 ms 8-spark fireworks animation timer).
- **Block C (`0x000cee60-0x000ceef4`, `bno=190`)**: Placed inside the unused `lv_spangroup_event` function in `.text`; contains `chk_t` and `hook_lcd_poll` (polls `/run/p_blk`, `/run/p_bye`, `/run/p_ngt` on every `updata_lcd_data` tick).
- **6 hooks in `mm_miner`**: `cali_param_get` (`0x3b9e0`), `lcd_regular_show_switch` (`0x450b6`/`0x450f2`), `lcd_hardware_update` (`0x45432`), `get_screen_index` (`0x4a9b4`), `lcd_switch_screen` (`0x4a5f6`), and `updata_lcd_data` (`0x4a6c0`).
- **Web UI (`dashboard.html`, `ino=77`)**: Exact `44,022 B` length with auto-balanced UBIFS 4 KB deflate blocks (`bno=5..10`), checked with `node --check` and full UBIFS CRC32/zlib verification (`1,561` nodes, `0` errors).

---

## Flashing Instructions

### Windows
1. Download [`firmware/Phosphor_OS_Nano3S_OC_v5.kdimg`](https://github.com/RobSwierk/PhosphorOS/raw/main/firmware/Phosphor_OS_Nano3S_OC_v5.kdimg) and unpack [`tools/AvalonHomeSeriesFirmwareUpgradeTool-windows-v2.2.1-0-gc3a400c-c137.zip`](https://github.com/RobSwierk/PhosphorOS/raw/main/tools/AvalonHomeSeriesFirmwareUpgradeTool-windows-v2.2.1-0-gc3a400c-c137.zip).
2. Verify SHA-256 of the `.kdimg` file: `B065F83AE0F8A124AF9EC7141E52E77EFB4E0EC9B3B358A3D5BD5802E424B29E`.
3. Run **Avalon Home Series Firmware Upgrade Tool**, select `Phosphor_OS_Nano3S_OC_v5.kdimg`, connect your Avalon Nano 3S in upgrade mode, and flash (only `app_ubi` is updated).

### Linux (`x86_64` / `arm64`)
1. Run the included Linux flasher script (verifies SHA-256, downloads official `k230_flash_cli`, and flashes to `SPI_NAND`):
   ```bash
   chmod +x tools/flash_linux.sh
   sudo ./tools/flash_linux.sh
   ```
2. If you prefer a Linux desktop GUI, download official [`kendryte/k230_burning_tool`](https://github.com/kendryte/k230_burning_tool/releases) and select `SPI_NAND` + `firmware/Phosphor_OS_Nano3S_OC_v5.kdimg`.

### After Reboot
- If this is a new device, pair and set it up normally using the official **Avalon Family** app.
- Open the Web UI in your browser to configure **Tuning (UC / UV / OC)**, **RGB LED**, **Filter**, or **Cooling**.
- Tap the front touch button to cycle through all 6 LCD screens.
- Open the **Diagnostics** tab and click **Test Block** to preview the animated `BLOCK FOUND!` fireworks screen on your LCD.

---

## Opis po polsku

Kompletna nakładka firmware **Phosphor OS v5** dla koparki **Canaan Avalon Nano 3S** (tylko partycja `app_ubi` pod `0x04200000` - wgranie nie kasuje kalibracji, Wi-Fi, pul ani partycji `data_ubi`). W katalogu `tools/` dołączony jest oryginalny program do wgrywania dla Windows oraz skrypt flashera dla Linuxa (`tools/flash_linux.sh`, korzystający z oficjalnego `kendryte/k230_flash`).

**Zgodność z oryginalną aplikacją Avalon:** Sposób pierwszej konfiguracji przy nowym sprzęcie, parowanie przez Bluetooth/Wi-Fi oraz normalna obsługa przez oryginalną aplikację **Avalon Family** pozostają bez zmian i działają tak samo jak na fabrycznym firmware.

### Co poprawiono i dodano w wersji v5
1. **Działający suwak jasności LED (`10-100%`)**:
   - W `mm_miner` funkcja `led_colorset` przekazywała czyste RGB na diody WS2812 bez uwzględnienia parametru jasności. W v5 panel skaluje kanały R/G/B przez wartość suwaka przed wysłaniem komendy `ledset`, dzięki czemu regulacja jasności działa płynnie.
2. **Uproszczona karta `Device` (własne logo przez oficjalną aplikację)**:
   - `cg_miner` (`http_post_file_handler`) ma na stosie twardy bufor `128 B` dla żądań `POST /usrdata`, co uniemożliwia stabilne wysyłanie plików graficznych z poziomu panelu Web. Przyciski uploadu logo usunięto z Web UI - własne zdjęcie/logo na 6. ekran można bez problemu wgrywać przez oryginalną aplikację **Avalon Family** (natywny transfer binarny).
3. **Działający wskaźnik filtra (%) + alert czyszczenia co 30 dni**:
   - `cg_miner` zwraca `Filter[<minuty>]` wyłącznie w komendzie `litestats` (stąd `Filter N/A` w bazowym Phosphor OS). W v5 panel odpytuje `litestats`, pokazuje pozostały poziom filtra w procentach (`Filter: XX%`) oraz udostępnia działający przycisk **Reset Filter** (`ascset|0,filter-clean,1`). Próg pojawienia się ikony `CLEAN FILTER` (`filter.png`) w `mm_miner` (`filtermesh_update`) zmieniono z fabrycznych 83,3 dni (`120 000 min`) na **30 dni pracy** (`43 200 min` / `720 h`).
4. **Poprawione ikony `Goodbye`, `Night Mode` oraz `Mining Start` (2,5-3,0 s)**:
   - Dodano lekki hook `hook_lcd_poll` w `mm_miner`: **Power Off** wyświetla `GOODBYE` (`bye.png`) przez **2,5 s** zanim wykona `sync && poweroff`, **Night mode** pokazuje `NIGHT MODE` (`7.png`) przez **2,5 s** przed zgaszeniem podświetlenia, a **Mining Start** (`9.png`) włącza się automatycznie na **~2,8 s** w momencie rozpoczęcia wydobycia po starcie, po czym wraca na ekran główny.
5. **Nowy ekran fajerwerków `BLOCK FOUND!` (tylko po trafieniu bloku)**:
   - Animowany ekran 8-iskrowych fajerwerków (`BLOCK / FOUND! / SOLO MINING WIN!`), który nie pojawia się w normalnej rotacji 6 ekranów, tylko aktywuje się automatycznie po wzroście `Found Blocks` w `summary` (lub na żądanie przyciskiem **Test Block** w zakładce **Diagnostics**). Dotknięcie przycisku na obudowie wraca do zwykłej rotacji.
6. **Pełny zestaw funkcji z poprzednich wersji**:
   - 8-stopniowy przełącznik `Tuning (UC / UV / OC)` dopasowany do kroku DAC `26 mV` + ostrzeżenie OC, 6 ekranów LCD 240x240, 12 ikon systemowych z animowaną obwódką, odblokowanie zasilaczy USB-PD 140 W+ / 28 V DC oraz 5-punktowa krzywa wentylatora.

---

## Support the Project / Wesprzyj projekt

If this firmware helped you get more out of your Avalon Nano 3S, consider buying a coffee on Ko-fi!  
Jeśli ten projekt okazał się pomocny dla Twojej koparki Avalon Nano 3S, możesz postawić kawę na Ko-fi:

<p align="center">
  <a href="https://ko-fi.com/neuragrowth">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ko--fi.com%2Fneuragrowth-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="ko-fi.com/neuragrowth" />
  </a>
</p>

---

## Disclaimer / Ostrzeżenie

> **WARNING:** Overclocking, undervolting, and modifying ASIC miner firmware are done at your own risk and may permanently damage your hardware or void warranty. This software is provided "as is" with no warranty and no liability for hardware damage, data loss, or electrical issues. Always monitor ASIC temperatures and USB-PD power supply load (especially on `OC +2` / `OC +3`).
