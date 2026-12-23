<p align="center">
  <img src="HAMIOS_LOGO.png" alt="HAMIOS Logo" width="200"/>
</p>

# HAMIOS 6

**Real-time HF propagation and DX monitor for radio amateurs — Windows, macOS, Linux and Raspberry Pi**

> v6.10.0 · December 2026 · Frank van Dijke · *Developed with Claude AI (Anthropic)*

[![Website](https://img.shields.io/badge/website-hamios.space-orange)](https://hamios.space)
[![Release](https://img.shields.io/github/v/release/fvdijke/HAMIOS?label=latest)](https://github.com/fvdijke/HAMIOS/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Raspberry%20Pi-blue)](https://github.com/fvdijke/HAMIOS/releases/latest)
[![Python](https://img.shields.io/badge/python-3.14-blue)](https://www.python.org)
[![Language](https://img.shields.io/badge/language-EN%20%7C%20NL%20%7C%20DE%20%7C%20FR-green)](https://github.com/fvdijke/HAMIOS)

<p align="center"><img src="https://hamios.space/images/v6beta/hamios6-propagation.webp" alt="HAMIOS 6 — propagation map and path forecast" width="900"/></p>

HAMIOS 6 is the current HAMIOS. Propagation, DX spots, satellites, lightning and your radio come together on a full-screen world map with glass panels on top — six views, one click apart:

| View | What you get |
|---|---|
| 🗺 **Map** | Briefing with verdict and recommendations (click to tune), propagation map per band from your QTH, grey line, DX spots, WSPR, My signal, Watchlist, the path forecast, live meteor scatter and NASA fireballs |
| 📶 **Bands** | 24-hour band radar in your local time, band activity, openings today, spots per continent |
| 🛰 **Sats** | Passes with naked-eye visibility, smooth satellites with footprints and orbits, Doppler tuning, rocket launches, SSTV from space (when the ISS sends pictures, with passes and alerts) |
| ☀ **Space** | Solar data, storm forecast, ionosondes, sunspots, live NASA SDO images, flare chances and meteor scatter (active shower, MS index, live MSK144) |
| 📟 **Console** | Your radio via CAT — Hamlib for 300+ radios (VFO, mode buttons, S-meter, PWR/SWR/ALC, Radio info with everything the radio reports), workable stations ranked by chance, beam view and rotator |
| 📻 **Listen** | EiBi broadcast schedules, numbers stations, digital-mode and picture-mode frequencies and your own list; one click to tune, through your radio or the SDR (TRX \| SDR switch per frequency); filter by target or language, antenna port kept per frequency |

Two extra windows, both **beta** and receive only (HAMIOS never transmits):

- **Decoder** — FT8, FT4, WSPR, JT65, JT9 and JS8Call, plus SSTV and WEFAX pictures (with a live status card; Start also decodes a picture you tuned in to halfway), from your radio's audio or the SDR; every station on its own map and on the main map. Over CAT the waterfall shows your radio's filter: width, IF shift, notch and contour.
- **SDR** — your own receiver without other programs: SDRplay RSP, HackRF One and RTL-SDR (libraries from your own installations), waterfall and spectrum, all common modes, WFM stereo with RDS, your own frequency list (edit, sort, flags in the waterfall), and a second sound output for a virtual audio cable to WSJT-X or fldigi.

English, Dutch, German and French. Source code: **[fvdijke/HAMIOS6](https://github.com/fvdijke/HAMIOS6)**.

## 🚀 Download HAMIOS 6

All files are on the **[latest release](https://github.com/fvdijke/HAMIOS/releases/latest)** — one file, no installer.

| Platform | File |
|---|---|
| Windows 10/11 (64-bit) | `HAMIOS6.exe` |
| macOS Apple Silicon (M1 and later) | `HAMIOS6-macOS-arm64.dmg` |
| macOS Intel | `HAMIOS6-macOS-intel.dmg` |
| Linux x86_64 | `HAMIOS6-linux-x86_64.AppImage` |
| Raspberry Pi 4/5, Linux arm64 | `HAMIOS6-linux-arm64.AppImage` (Raspberry Pi OS 13 or Ubuntu 24.04+) |

- **Windows:** put `HAMIOS6.exe` in an empty folder of its own and run it. SmartScreen may warn because the EXE is not signed: *More info → Run anyway*.
- **macOS:** open the DMG and drag HAMIOS 6 to Applications. The app is not signed by Apple: the first time, open *System Settings → Privacy & Security* and click *Open Anyway*.
- **Linux / Raspberry Pi:** `chmod +x HAMIOS6-linux-*.AppImage` and start it.

HAMIOS 6 has its own folder and settings. On the first start it can copy your HAMIOS 5 settings; HAMIOS 5 itself is never changed, so both can be installed side by side.

---

# HAMIOS 5.9.1 — previous version (Windows)

HAMIOS 5 keeps the classic panel interface. It is no longer developed, but stays available: **[HAMIOS5.exe (v5.9.1)](https://github.com/fvdijke/HAMIOS/releases/tag/v5.9.1)**. The source code of HAMIOS 5 is in this repository; the documentation below is about HAMIOS 5.

## Overview

HF Propagation & Atmosphere Monitor gives amateur radio operators real-time insight into HF propagation conditions, solar weather, DX cluster activity, shortwave schedules, satellite tracking, lightning detection, and direct radio control — all in a modern, fully customisable dark-theme GUI built with PySide6/Qt6.

**Fully bilingual** — switch between English and Dutch at any time via Settings → About.

---

## ✨ Features

| Category | Description |
|---|---|
| 💡 **Propagation Advice** | Verdict with evidence and up to five recommendations (band → mode + frequency → direction → time window), confirmed by real WSPR, DX-cluster and PSKReporter spots; events (NOAA R/S/G, shock, Bz, sporadic-E, meteor showers), coming hours, explanatory tooltips; click → great-circle path on the map and CAT tuning |
| 📡 **Measured propagation** | One central model calibrated on the nearest ionosonde (KC2G/GIRO) and NOAA D-RAP absorption, with skip zone, day/night from the real sun at your QTH |
| 📶 **Bands now** | Probability per band (160m–6m) right now, day/night rating and trend, MUF/LUF, click to tune via CAT |
| 🗓 **Next 24 hours** | Rolling band heatmap from now with the MUF/LUF curve on the same time axis |
| 📡 **Ionosondes** | Measured ionosphere near your QTH: foF2 → highest NVIS band, MUF(3000) → highest DX band, measured vs model, 12 nearest stations |
| 🛰 **Satellite Passes** | Passes of your tracked satellites for the next 24 h (rise, duration, max elevation, direction) with an alert 5 minutes before each pass |
| ☀ **Solar / Ionosphere** | SFI, SSN, K/A index, X-ray class, real-time solar wind (speed, density, Bz) |
| 🌩 **Storm Forecast** | NOAA 3-day geomagnetic storm probability (G1–G4+) and the 27-day outlook |
| 📈 **Charts** | Kp 48 h, Bz 24 h, GOES X-ray 24 h, solar and band history (24h/7d/30d/1y) |
| 🛰 **WSPR Live** | Real WSPR spots around your QTH via wspr.live (→ your region heard elsewhere, ← distant stations heard in your region) |
| 📡 **Live DX Spots** | DX cluster, band/continent filter, heatmap, click to tune |
| 📡 **PSKReporter** | FT8/FT4 reception reports as paths on the map |
| 🌍 **World Map** | 4096×2048 map with overlays (see below) |
| 🪟 **Tiled layout** | Panels always fit together; four layouts (Map centre, Operating, Analysis, Default), drag to rearrange, layout lock |
| ⚡ **Lightning** | Live Blitzortung.org feed, QRN advice, proximity alert |
| 🔔 **Alerts** | Solar, propagation, weather and satellite alerts |
| 📻 **EIBI / FT8 / SpyStations** | Shortwave schedule, digital-mode reference, numbers stations — all with CAT tuning |
| 📟 **CAT Interface** | Yaesu, Kenwood/Elecraft, Icom CI-V — live frequency in the header |
| 📐 **HAM Antenna Designer** | Bundled antenna designer v3.0.1: lengths, matching, cable loss, SWR sweep, radiation patterns and schematic drawings; follows the HAMIOS language |
| 💾 **Profiles** | Save complete workspaces (settings + layout + window geometry) |
| 🌐 **Bilingual** | English / Dutch, switch via Settings → About |

---

## 🗺️ Map Overlays

Toggleable via the **🗺 Overlays** button in the header:

- Day/night terminator and grey line (NOAA solar calculator, incl. refraction — within ~1°)
- **Aurora** — NOAA OVATION measured probability, smooth green → yellow → red
- **Propagation map** — probability that the chosen band carries the path from your QTH to every point on Earth (same model as the advice, incl. skip zone)
- **HF absorption** — NOAA D-RAP: where HF is absorbed after a flare or proton event
- Sun and Moon position with live phase icon and QTH horizon indicator (▲/▼)
- Maidenhead locator grid — hover shows the sub-squares and the 6-character locator
- **DXCC callsign country codes** — hover a country for all its prefixes
- Graticule (10° / 20° / 30° step)
- Live DX spots and **PSKReporter** paths coloured by band
- Satellite positions, orbit paths, footprints
- Lightning strikes with ripple rings and alert radius circles
- Great-circle path from your QTH (click the map or a recommendation)

---

## 🚀 Installation

### Ready-to-use EXE (Windows, no Python needed)

1. Download **[HAMIOS5.exe](https://github.com/fvdijke/HAMIOS/releases/tag/v5.9.1)** from the v5.9.1 release
2. Place in an empty folder
3. Run — the world map is **automatically downloaded** on first start (~1–4 MB)

### From source

```bash
git clone https://github.com/fvdijke/HAMIOS.git
cd HAMIOS
pip install PySide6
pip install pyserial websocket-client   # optional
python HAMIOS5.py
```

### Dependencies

| Package | Required | Purpose |
|---|---|---|
| PySide6 | ✅ Yes | GUI framework (Qt6) |
| pyserial | Optional | CAT radio interface |
| websocket-client | Optional | Live lightning detection |

---

## ⚙️ Configuration

All settings are stored in `hamios_config.json` (auto-created on first run) and applied live without restart:

- **Station** — callsign, QTH (lat/lon or Maidenhead), mode, power, antenna
- **Map** — graticule step, Maidenhead / overlay font sizes, sun/moon icon sizes
- **Lightning** — fade duration, alert radii, animation scale, beep settings
- **Alerts** — K-index threshold, X-flare alert, satellite zone ping
- **CAT** — serial port, radio type presets (FT-950, FT-817, TS-590, K3…)
- **Layout** — save/load named profiles, snap-grid

---

## 📟 CAT Radio Interface

Configure via **⚙ Settings → CAT**. Supports:

- **Yaesu FT-950 / 2000 / DX series** — 8-digit FA command, default 38400 baud
- **Yaesu FT-817 / 857 / 897** — FA command
- **Kenwood / Elecraft** — 11-digit FA command
- **Icom CI-V** — binary BCD protocol

Live frequency displayed in the header bar. Click any frequency in the DX, EIBI, FT8, or SpyStations panel to tune directly.

---

## 🛰️ Satellite Tracking

- TLE data from SatNOGS DB and AMSAT (Amateur, ISS, Weather, CubeSat), with protection against download blocks and a warning when the data is outdated
- Orbit model: Kepler + J2 perturbation — within ~10 km of SGP4 over a day
- Real-time position, configurable past/future orbit paths, footprint
- **Satellite Passes panel** — next 24 hours: rise time, countdown, duration, max elevation, direction
- **Pass alert** — 5 minutes before a pass (on/off and minimum elevation in Settings → Alerts)
- **Zone ping** — tone when a satellite rises above / sets below your horizon

---

## ⚡ Lightning / QRN

- Live WebSocket feed from Blitzortung.org
- Animated ripple rings: central flash + 2 expanding rings (white → yellow → orange)
- QRN level based on strikes within 2000 km of QTH
- Configurable animation scale in **Settings → Lightning**
- Header alert + acoustic tick when storms are within threshold distance

---

## 📁 File Structure

```
HAMIOS/
├── HAMIOS5.py              ← Entry point
├── HAMIOS5.spec            ← PyInstaller build spec
├── hamios.ico
│
└── hamios5/                ← Python package
    ├── mainwindow.py       ← Main window + panel layout
    ├── mapview.py          ← Hardware-accelerated map (4096×2048)
    ├── layers.py           ← Lightning / Satellite / DX overlay layers
    ├── panels5.py          ← All floating panel widgets
    ├── charts.py           ← NOAA data manager + chart widgets
    ├── config.py           ← AppConfig dataclass (JSON persistence)
    ├── cat_interface.py    ← CAT serial protocol implementation
    ├── cat_monitor.py      ← CAT terminal window
    ├── settings_dialog.py  ← Settings dialog
    ├── sat_dialog.py       ← Satellite tracking dialog
    ├── spy_dialog.py       ← SpyStations dialog
    ├── eibi_dialog.py      ← EIBI shortwave browser
    ├── ft8_dialog.py       ← FT8/digital frequency reference
    ├── help_dialog.py      ← Searchable help
    └── theme.py            ← Dark theme constants
```

Auto-created runtime files (not in repository):

| File | Description |
|---|---|
| `hamios_config.json` | All settings, panel positions, CAT config |
| `worldmap_eq.jpg` | Standard resolution world map (auto-downloaded) |
| `worldmap_eq_hires.jpg` | 4K world map (auto-downloaded) |
| `hamios_tle.json` | Satellite TLE data (refreshed from CelesTrak) |
| `HAMIOS_history.csv` | 90-day band reliability history |

---

## 🙏 Data Sources

| Source | Data |
|---|---|
| [NOAA SWPC](https://www.swpc.noaa.gov/) | Solar data, K-index, Bz, X-ray, storm forecast |
| [DXWatch.com](https://dxwatch.com/) | Live DX cluster |
| [Blitzortung.org](https://www.blitzortung.org/) | Worldwide lightning detection (WebSocket) |
| [eibispace.de](https://www.eibispace.de/) | EIBI shortwave schedules (Eike Bierwirth) |
| [CelesTrak](https://celestrak.org/) | Satellite TLE data (Dr. T.S. Kelso) |
| [Wikimedia Commons](https://commons.wikimedia.org/) | NASA Blue Marble world map |

All connections use standard HTTPS/WebSocket. No personal data is transmitted.

---

## 📋 Changelog

### v5.9.1 — November 2026
- **Much lighter and faster**: idle CPU from ~33 % to ~3 % of one core (tables are filled in one go and only changed cells are updated); start-up from ~10 s to ~4 s (time zone of the QTH loaded once in the background and remembered); applying a setting from ~4.6 s to ~0.1 s; EIBI window opens in under a second; smoother panning of the map
- **Help fully updated**: how to arrange panels (splitting, tabs, moving tabs, swapping, closing and restoring), all v5.9 features, start screen and updates, CAT types and rotator, HAM Antenna Designer
- EIBI: the header line of the schedule file is no longer listed as a station
- **No more HTTP 429 from Wikimedia and PSK Reporter**: HAMIOS now identifies itself with a contact address (Wikimedia requires this), and the start-up check uses a light request instead of a real PSKReporter query (which counted against its 5-minute limit) or a full map download

### v5.9 — November 2026
- **My signal**: where your own callsign was heard in the last hour (PSKReporter and WSPR) — receivers, farthest distance and best SNR per band
- **Path forecast**: chance per band for the next 24 hours on the path to any place (map click, recommendation, locator or callsign), with the best windows
- **Watchlist**: wanted callsigns, prefixes or countries; alert, Windows notification and sound when spotted on a band that is open on that path
- **Azimuthal map** centred on your QTH (bearing = antenna heading), with DX spots; click to turn a rotator (Yaesu GS-232 or Hamlib rotctld)
- **Model vs reality**: per band how often the propagation model agrees with real WSPR/PSKReporter paths (kept 30 days)
- **Doppler**: Doppler-corrected downlink/uplink of tracked satellites (SatNOGS transmitters), tune or follow via CAT
- **CAT via Hamlib rigctld and flrig**: practically every radio
- **Full DXCC database (cty.dat)**, updated monthly
- **Propagation model**: D-layer absorption near both ends of long paths now counts — no more open low bands to the other side of the world at noon
- Update badge also in the header and in Settings → About; unused Sporadic-E module removed

### v5.8.4 — November 2026
- **Update check**: the splash screen checks GitHub for a newer version and shows **UPDATE AVAILABLE** (click to open the download page); silent when offline
- **Full code review** — 18 fixes, look and feel unchanged:
  - Kp and X-ray charts showed the oldest reading as the current value (Kp from ~45 h ago); they now show the newest
  - A 6-character locator in Settings gave coordinates up to ~70 km off the square centre
  - DX cluster polling only started via a font-size setting; every settings change triggered an extra fetch
  - Band history is now stored in `config/` (old file is merged automatically) and the Bz column is filled
  - Moon position more accurate (error from ~1.7° to ~0.1°)
  - Storm forecast follows the NOAA categories (G3–G5 is one probability; no fake 0 % for G4+)
  - Propagation overview: DX routes from the model for your own QTH (no longer fixed Europe rules); Sporadic-E season for the southern hemisphere
  - Advice in AM uses phone frequencies (was FT8); FM only on 10m/6m
  - CAT: FT-817/857/897 binary protocol (did not work before), Kenwood/Elecraft mode command, Icom echo handling and mode setting, new type for FT-991/710/DX10/DX101 (9-digit frequency)
  - EXE: the local clock follows the QTH time zone again (timezonefinder was missing)
  - More robust NOAA fetch, lightning connection, WSPR QTH change and shutdown; own-continent filter covers West Africa, Middle East and European Russia

### v5.8.3 — September 2026
- **Propagation overview** is back: the card-style advice panel from before v5.7, as an extra panel next to Propagation Advice — eleven fixed cards (best bands, geomagnetic, solar activity, solar wind, flares, time of day, mode/power, auroral absorption, Sporadic-E, DX routes, overall), with band percentages from the calibrated model
- A card whose content changes shows a blinking dot for 5 minutes
- A tab group with only one visible panel now shows it as a normal panel with its own title bar

### v5.8.2 — September 2026
- **Much lower CPU use**: idle from ~16 % to ~4 % of one core — lightning dots are cached, and only the areas around the growing strike rings are redrawn instead of the whole map
- **HF absorption (D-RAP)**: a status line on the map shows the NOAA data time and the peak absorption, so an empty layer on a quiet sun no longer looks broken

### v5.8.1 — September 2026
- **Themes** (Settings → Layout): **Night** (default), **Day** (light) and **High readability** (high contrast, larger text)
- **Theme designer**: build your own theme — backgrounds, text, accent and status colours, text size — with a live preview and a contrast check
- A new theme is applied after a restart; the **Restart now** button saves everything and restarts HAMIOS

### v5.8 — September 2026
- **HAM Antenna Designer v3.0.1** (📐 button), fully reviewed:
  - **Correct wire lengths**: insulation is applied relative to bare wire; earlier versions cut wire antennas 2–5 % too short
  - **IARU Region 1 or 2** band plan, 60 m added
  - **SWR** from the complex impedance, taken behind the balun/unun
  - **Matching networks** for real and complex loads, each verified, with E12 values
  - **Cable loss** for all 44 cables, including the extra loss from SWR on the line
  - **SWR sweep** of the antenna as built, and **radiation patterns** computed from the geometry over real ground
- **New antenna drawings**: radiator, counterpoise, feed line, balun/unun and ground point clearly marked, with no text over the drawing; day/night theme, 2D/3D, printable SVG export
- **New Smith-chart logo** for the antenna designer

### v5.7 — September 2026
- **One propagation model, calibrated on the real ionosphere**: nearest ionosonde (KC2G/GIRO) and NOAA D-RAP absorption; skip zone on short paths; day/night from the real sun at your QTH
- **Smart propagation advice**: recommendations confirmed by real WSPR, DX-cluster and PSKReporter spots, events, coming hours, explanatory tooltips, path on the map
- **Tiled panel layout**: four layouts (Map centre, Operating, Analysis, Default) and a layout lock
- **New panels**: Ionosondes (measured ionosphere) and Satellite Passes with an alert before each pass
- **New map layers**: propagation map from your QTH per band and NOAA D-RAP HF absorption; smooth OVATION aurora
- **Accuracy**: grey line and day/night terminator were up to ~6° (≈25 min) too far east — now within ~1°; satellite positions were hundreds of km off — now ~10 km
- **Data**: real WSPR spots via wspr.live, real-time solar wind (Bz), 27-day outlook; NOAA data only downloaded when it can have changed
- **UI**: checkboxes with an amber tick, dropdown arrows, remaining Dutch texts translated, HAM Antenna Designer follows the HAMIOS language
- **Performance and polish**: CPU use during operation ~120 % → ~25 %, propagation model 2.5× faster; fully bilingual (EIBI, FT8, SpyStations, CAT, Help); moon phase as seen from your QTH; menus close on outside click; new installations start without overlays

### v5.6 — September 2026
- Satellite TLE data from SatNOGS and AMSAT with protection against download blocks and a warning when outdated
- Map renders about twice as fast; mouse-over for DXCC prefixes and Maidenhead squares; FT8 frequencies in MHz

### v5.5 — July 2026
- **New antenna tool — HAM Antenna Designer**: the built-in antenna calculator has been replaced by the standalone HAM Antenna Designer (📡 Antenna button) — 20+ documented antenna designs (verticals, dipoles, EFHW, loops, Yagi, Moxon, quad, J-pole, SWL receive antennas), sourced formulas, build notes, schematic drawings, SWR table, Smith chart, radiation patterns and feedline-loss comparison
- **TLE caching fixed**: satellite TLE data is no longer re-downloaded at every startup — an existing cache is now detected correctly and only downloaded once when missing
- **TLE age display**: splash screen and Satellite window now show how old the cached TLE data is (e.g. "34 KB · 3 d"); manual refresh via ↻ button unchanged
- **Faster startup**: main window is no longer built twice when the splash screen is enabled — roughly halves startup time and removes duplicate background connections (Blitzortung WebSocket, timers)
- **EiBi language codes corrected**: `SWA` (Swahili) and `SWE` (Swedish) now translate correctly (previously dead `SW` entries)
- **Translation fix**: missing Dutch text for satellite cache status ("{n} satellieten uit cache")
- **Code quality**: large cleanup pass — unused imports, dead code and duplicate definitions removed across all modules; unit test suite repaired (39 tests green)

### v5.4 — June 2026
- **Resources Manager Tab**: New Settings tab to manage all online resource URLs (9 categories: Solar, Satellites, WSPR, DX, Lightning, Schedules, Map)
- **Resource Testing**: Per-URL connectivity test button showing HTTP status and timeout errors
- **Resource Investigation**: Discover alternative endpoints (mirror servers, backup APIs) with built-in guidelines
- **Automatic URL Saving**: Resource URL changes saved instantly without restart
- **Reset to Defaults**: Quick button to restore all URLs to HAMIOS defaults
- **Lightning Panel Improvements**: 
  - Separate enable/disable (WebSocket connection) from overlay visibility (map display)
  - Configurable font size for radius labels (5-72pt in Settings)
  - Independent control of connection vs. visibility
- **WSPR Sorting Fixes**: Numeric columns (frequency, SNR, distance, azimuth, time) now sort correctly with proper numeric comparison
- **Profile Loading**: Fixed config update when loading profiles; proper _save_cfg() implementation
- **Full Bilingual Documentation**: Help section covers all Resources Manager features in English & Dutch

### v5.3 — June 2026
- **Profile Management System**: Save/load complete workspaces (config + panel layout + window geometry) as named profiles or default backup
- **MUF/LUF Forecast Panel**: 24-hour Maximum/Minimum Usable Frequency visualization with gridlines, band-zone colors, and real-time indicator
- **WSPR Live Feed**: Real-time WSPR QSO table with sortable columns (callsign, grid, frequency, SNR, distance, path, UTC time)
- **Panel Visibility Button**: Quick 🪟 header button to toggle panel visibility without opening settings
- **Online Resource Monitoring**: 9-category connectivity check on splash screen (NOAA, CelesTrak, WSPRnet, DXWatch, PSK Reporter, Blitzortung, EIBI, Wikimedia, HamQSL)
- **Improved Headers**: Better contrast and organization across all panels
- **Graph Improvements**: MUF/LUF forecast now with band-zone background coloring, gridlines, and clean minimal design

### v5.2 — June 2026
- **EIBI**: list now sorted by kHz (numeric) by default; station name moved to second column
- **Satellite tracking**: configurable orbit path line width (Settings → Map)
- **Settings / Map tab**: all controls now apply live (no restart needed); labels fully translated EN/NL

### v5.1 — May 2026
- Header clock timezone derived automatically from QTH coordinates (via `timezonefinder`)
- Graceful fallback to OS system timezone if `timezonefinder` is not installed
- Splash screen checks: folder access (create/write/read/delete) + internet connectivity

### v5.0 — May 2026
- Complete rewrite to PySide6 / Qt6
- Hardware-accelerated world map — no PIL/Pillow dependency
- Ready-to-use EXE — no Python installation required

---

## 🤝 Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

*© 2026 Frank van Dijke · Open-source amateur radio software*
*Developed with [Claude AI](https://claude.ai) (Anthropic) · PySide6 · Python 3.10+*
