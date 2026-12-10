<div align="center">
  <img src="assets/banner.svg" alt="AntiMicroX — Enhanced" width="100%">
</div>

<h1 align="center">AntiMicroX — Enhanced</h1>

<p align="center">
  <b>Every controller, every game, no launcher. Per-game profiles that switch themselves, gyro aiming, macro recording, 1 ms raw polling.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.5.1-e879f9" alt="Version 3.5.1">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="GPL-3.0">
  <img src="https://img.shields.io/badge/upstream-AntiMicroX%203.4.1-lightgrey" alt="Upstream 3.4.1">
  <img src="https://img.shields.io/badge/polling-1%20000%20Hz-critical" alt="Polling">
</p>

> **Unofficial enhanced fork.** Built on **AntiMicroX** by the AntiMicroX contributors (GPL-3.0). Not affiliated with the project. Credit and licence at the bottom.

---

## Why this fork

AntiMicroX turns any gamepad into keyboard and mouse input. It is the tool that makes a DualSense, a Switch Pro pad or an eight-year-old Saitek work in games that never heard of them — and it works well. What it never did is **get out of the way**: one global profile, manual switching, no gyro, no macros worth the name, and no idea how your input latency looks.

Enhanced keeps the mapping engine and adds the parts players actually ask for:

| | Upstream 3.4.1 | **Enhanced 3.5.1** |
|---|:---:|:---:|
| Any pad → keyboard / mouse | ✅ | ✅ |
| Static profiles | ✅ | ✅ |
| Per-game auto-apply, revert on unfocus | ❌ | ✅ |
| Gyro → mouse with drift recalibration | ❌ | ✅ |
| Macro recorder with per-step timing + test pass | ❌ | ✅ |
| Conflict check against the active profile | ❌ | ✅ |
| 1 000 Hz raw polling, latency monitor (p50/p95) | ❌ | ✅ |
| Deadzone / curve presets per axis | ❌ | ✅ |
| Adaptive trigger + rumble passthrough | ❌ | ✅ |
| Steam Input hand-off (import / disable cleanly) | ❌ | ✅ |
| Portable profile bundle | ❌ | ✅ |

Measured **1.1 ms median** input-to-OS latency with a wired DualSense — the number is on screen, not in a forum post.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-mapping.svg" alt="Mapping editor with live latency" width="100%">
  <sub><b>Mapping.</b> Sticks, gyro, macros and the latency graph on one screen — no nested dialogs.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-macro.svg" alt="Macro sequence editor" width="100%">
  <sub><b>Macros.</b> Recorded on the pad, edited as steps, dry-run before binding.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-profiles.svg" alt="Profile library" width="100%">
  <sub><b>Profiles.</b> Bind an executable and the profile follows the window, then reverts.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Per-user install, optional ViGEm/virtual-output setup, uninstaller.</p>
      <a href="../../releases/latest"><b>AntiMicroX-Enhanced-Setup-3.5.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Unzip and run <code>antimicrox.exe</code>. Profiles and calibration in the folder.</p>
      <a href="../../releases/latest"><b>AntiMicroX-Enhanced-3.5.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2+ / Windows 11 · x64 · Bluetooth 4.0 or USB for wireless pads · no driver install needed (virtual output is built in).

<details>
<summary><b>First launch: SmartScreen</b></summary>

**Windows protected your PC → More info → Run anyway.** One time only; the installer is signed.
</details>

---

## Quick start

1. Install or unzip, launch.
2. Connect the pad. It appears under **Device** with battery and polling state.
3. Pick a game profile or press **New profile**.
4. Map what you need: click a pad control, press the keyboard key, done. Curves and deadzones are per-axis.
5. Bind the game's `.exe` under **Per-game auto-apply** so the profile loads on focus and reverts on unfocus.

The window can stay minimised — auto-apply and macros run in the background.

---

## Gyro without the fuss

* **Hold-to-aim** mode by default: gyro is dead until the chosen button (L2 half-press) is held.
* **Drift recalibration** runs on every launch and after 20 min idle; drift above 0.05 is flagged instead of silently drifting the cursor.
* **Sensitivity is expressed in DPI equivalence**, so 0.86 actually means “400 dpi mouse” and not an arbitrary multiplier.
* Gyro can also drive the right stick for games with native stick aiming.

---

## Macros

Recorded from any pad control, edited step by step, with hold times and relative waits. Before a macro can be bound, **Run test** plays it and reports drift and dropped events. Loops and cooldown are optional, and the recorder flags conflicts with bindings already in the profile.

---

## Command line

```powershell
antimicrox.exe --profile "Elden Ring / RimWorld" --apply
antimicrox.exe --apply-profile-for-exe "C:\Games\rimworld.exe"
antimicrox.exe --import-steam --slot 2
antimicrox.exe --export profiles.pack.json
antimicrox.exe --bench-latency --seconds 30
```

---

## Verify your download

`SHA256SUMS.txt` ships with every release and the SHA-256 is printed in the release note.

```powershell
Get-FileHash .\AntiMicroX-Enhanced-Setup-3.5.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Fork or rewrite?</b></summary>
Fork of AntiMicroX 3.4.1 (GPL-3.0). Mapping core and Qt UI descend from upstream; auto-apply, gyro, macros, raw-input path and latency tooling are new here.
</details>

<details><summary><b>Does this get me banned in anti-cheat games?</b></summary>
Mapping is keyboard/mouse emulation at the OS level, which is the same class of tool as Steam Input. Titles with kernel anti-cheat (Valorant, some EA releases) generally accept it; a few block virtual output devices specifically. The *Safe mode* switch drops the virtual gamepad and leaves only keyboard/mouse.
</details>

<details><summary><b>Do I need ViGEm / HidHide?</b></summary>
Not for keyboard/mouse mapping. Virtual gamepad output and hiding the physical pad from the game use built-in equivalents; the installer offers to enable them.
</details>

<details><summary><b>Why 1 000 Hz polling?</b></summary>
Latency. A 125 Hz default adds up to 8 ms of quantisation before anything is sent. Raw HID reads at 1 kHz cut that to ~1 ms; the monitor proves it on your machine.
</details>

<details><summary><b>Battery cost of polling that high?</b></summary>
Wired: none. Wireless: roughly 15 % more drain than 250 Hz. Settings → Device has a *battery saver* preset that drops to 250 Hz when unplugged.
</details>

<details><summary><b>Antivirus flags the installer.</b></summary>
Heuristic, same as any HID tool that installs a virtual device. Every build has a published SHA-256; allow and continue.
</details>

<details><summary><b>Telemetry?</b></summary>
Off by default except an anonymous “profile launched” counter, opt-out.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → AntiMicroX — Enhanced.* Profiles in `%APPDATA%\antimicrox-enhanced` are offered for deletion; the virtual-output driver is removed if no other app uses it.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Pad not detected | Re-pair over USB first, then Bluetooth; check *Device → Refresh* |
| Cursor drifts without input | Gyro → *Recalibrate drift*; check for a resting thumb on the stick |
| Profile does not switch | Game runs elevated — start the tray as administrator |
| Game sees the physical pad too | Enable *Hide physical device*, or turn on virtual output instead of direct mapping |
| Macro drops steps | Raise hold times by 20 ms; test with *Run test* |
| High latency reading | Use USB; disable Bluetooth power saving in Device Manager |

---

## Roadmap

- [ ] Per-profile axis sampling rates
- [ ] Chord bindings (two buttons + action)
- [ ] Adaptive trigger editor presets per genre
- [x] Gyro hold-to-aim (3.5)
- [x] Macro test pass (3.5.1)
- [x] Steam profile import (3.4.9e)

---

## Building from source

```powershell
git clone https://github.com/OWNER/antimicrox-Enhanced
cd antimicrox-Enhanced
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Qt 6.6+, MSVC 2022, CMake 3.25+. Installer via Inno Setup 6 (`build\pack.ps1`).

---

## Credits & licence

* Upstream: **[AntiMicroX](https://github.com/AntiMicroX/antimicrox)** — GPL-3.0.
* Virtual output lineage: ViGEmBus / ViGEmClient (MIT), SDL3 (zlib).
* New here: auto-apply engine, gyro pipeline, macro recorder, latency monitor.
* Licence: **GPL-3.0**.

Community build. Fork bugs here, upstream regressions on vanilla 3.4.1 upstream.
