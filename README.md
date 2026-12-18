# N95 Laptop — macOS Sonoma Hackintosh (staging EFI)

Built by inspecting the actual machine live in Puppy Linux (read-only):
Intel N95 · iGPU `8086:46D2` rev `0x00` · BOE eDP 1920×1080 · 8 GB DDR4-2400
(single stick) · RTL8821CE Wi-Fi/BT (`10ec:c821` / USB `0bda:c821`) ·
ESSX8336 audio codec (I2S/SOF) · Himax I2C touchpad · AMI BIOS
`X886_A25…` 2024, Secure Boot OFF · **no internal disk fitted** (only a
USB-enclosure SSD with Ventoy+Puppy), SATA ports link-down, eMMC not populated.

Target: **macOS Sonoma 14.8.9** (the exact branch WhateverXe requires for
Sonoma) + WhateverXe 0.8.7 / WhateverXe Graphics 0.4.6.

## Status

`EFI/` in this folder is a **staging EFI** (21 MB) — copy it to the ESP of
the installer USB / internal SSD ESP when you have them. It is **not** yet
on any boot partition and nothing on your current Puppy/Ventoy disk was touched.

- `config.plist` passes `ocvalidate` (OpenCore 1.0.8) with no issues.
- ACPI dumps of this exact firmware: `acpi/` (raw), `dsl/` (iasl disassembly).
- Downloaded components + WhateverXe Graphics pkg: `downloads/`
  (re-download the pkg on macOS if easier: b00t0x/WhateverXe-Graphics releases).

## What's inside

- **SSDTs** (compiled with iasl for this DSDT, sources in `ssdt-src/`):
  PLUG-ALT tailored to CP00–CP03 (your 4 threads, `PR00` path),
  AWAC-DISABLE (AWAC present), EC-USBX (fake EC `ACID0001` + USBX; real EC is `H_EC`),
  SBUS-MCHC (SBUS present, MCHC missing), PNLF under `GFX0` with `_UID 0x13`.
- **Graphics:** Lilu 1.7.2 → AMFIAnchor 0.1.2 + AMFIAnchorInjector →
  WhateverXe 0.8.7. **WhateverGreen is intentionally absent** (must not run
  together with WhateverXe). Boot-args `-allow3d -disablegfxfirmware -igfxdvmt`;
  DeviceProperties carry the 60 MB DVMT fallback
  (`framebuffer-patch-enable=01000000`, `framebuffer-stolenmem=0000C003`)
  because i915 reports 60 MiB stolen (`0x3c00000`) on this machine.
  `csr-active-config=03080000`.
- **CPU:** `ProvideCurrentCpuInfo=true`, `AppleXcpmCfgLock=true`,
  CpuTscSync enabled. CpuTopologyRebuild is present but **disabled**
  (N95 is E-cores only; proven Alder Lake laptop EFIs ship it disabled).
- **Wi-Fi (experimental):** RTL88WiFi 1.0.0 + IO80211FamilyLegacy +
  IOSkywalkFamily + AMFIPass, exactly per upstream's Sonoma snippet
  (incl. the `IOSkywalkFamily` Exclude block, `MinKernel 23.0.0`).
  Verified by upstream on Sonoma 14.8.9 only. WPA2/mixed only;
  no WPA3-only, hidden SSIDs, AirDrop or Continuity.
  ⚠️ AMFIPass is there *only* for this Wi-Fi stack. If graphics/WEX
  misbehaves, try disabling the whole Wi-Fi group (AMFIPass + 3 Wi-Fi kexts
  + the Block entry) before anything else.
- **Bluetooth:** RealtekBluetoothFirmware 1.0.2 (Info.plist includes the
  `0bda:c821` RTL8821C personality) + BlueToolFixup 2.7.2, with the standard
  Monterey+ NVRAM keys. Internal BT USB port must be in the final USB map.
- **Input/power:** VoodooI2C 2.9.1 + services/GPIO/input/HID (Himax touchpad),
  VoodooPS2Controller 2.3.8 + keyboard plugin, BrightnessKeys,
  VirtualSMC 1.3.8 + SMCProcessor + SMCBatteryManager, RestrictEvents.
- **USB:** USBToolBox + **UTBDefault (temporary all-ports map)** +
  XHCI-unsupported, `XhciPortLimit=true`. This is install-phase only —
  see "After install".
- **Audio:** no AppleALC (nothing for it to drive — ESSX8336 is an
  I2S/SOF codec, not HDA). HDMI/DP audio is native; internal speakers/mic
  are expected **not** to work. Use USB/BT audio.
- **SMBIOS:** `MacBookPro16,2` with **placeholder** serials
  (`C02000000000`…). Generate your own unique values with GenSMBIOS
  (MacBookPro16,2) and fill `PlatformInfo > Generic` **before** signing
  into iCloud/App Store.

## BIOS checklist (do this in setup before installing)

- Secure Boot: **Disabled** (already off — verify)
- DVMT / Shared Memory: set **96 MB** if the option exists; if it's fixed
  at 60 MB, leave it (config already handles 60 MB)
- CFG Lock: disable if present (config quirk covers it if locked)
- Above 4G Decoding: enable if present
- Fast Boot: Disabled · USB Boot: Enabled · SATA mode: AHCI
- VT-d: either way (config sets `DisableIoMapper=true`)

## Install steps

1. **Get an internal drive.** Fit an internal SATA SSD (check the bay/M.2
   options — none is currently detected). Do not overwrite the current
   Ventoy/Puppy USB SSD until Puppy is backed up elsewhere.
2. **Make a Sonoma installer USB** (≥16 GB, FAT ESP): on a Mac use
   `createinstallmedia` with the Sonoma 14.8.9 installer app; on Windows use
   GibMacOS + the Dortania Windows method. (On this Linux machine the
   alternative is the OpenCore `macrecovery.py` Recovery-USB method with a
   spare flash drive — ask and it can be prepared here.)
   Full walkthrough: https://dortania.github.io/OpenCore-Install-Guide/installation/installation-process.html
   and Alder Lake notes: https://chriswayg.gitbook.io/opencore-visual-beginners-guide/advanced-topics/using-alder-lake
3. Copy this folder's `EFI/` to the installer USB's ESP (root of the FAT
   partition). Boot the USB (F12), pick the installer in OpenCore.
4. Disk Utility → erase the internal SSD as **APFS, GUID**, install Sonoma.
   First boots may take a while/reboot twice — normal.
5. Reboot via the USB EFI into the new macOS, finish setup (tethered
   phone USB or the RTL88WiFi kexts can provide network).
6. Copy `EFI/` to the internal SSD's ESP (mount it in Terminal:
   `sudo mount -t msdos /dev/disk0s1 /Volumes/EFI`), unplug the USB, and
   confirm it boots standalone. Keep the USB EFI as backup.
7. **Graphics driver:** install `WhateverXe-Graphics-0.4.6.pkg`
   (in `downloads/` here, or from
   https://github.com/b00t0x/WhateverXe-Graphics/releases), then reboot.
   Check About This Mac → System Report → Graphics: you want Metal
   supported and **not** "7 MB / No Kext Loaded".
   If you get 7 MB: confirm kext/pkg are the matched latest pair, that
   WhateverGreen is absent, that AMFIPass (Wi-Fi) isn't interfering
   (try disabling the Wi-Fi group), and that DVMT is 96 MB *or* the 60 MB
   fallback properties are present (they are).
8. Remove `-v keepsyms=1 debug=0x100` from boot-args once installed
   (keep `-allow3d -disablegfxfirmware -igfxdvmt`).

## After install (USB mapping — required for sleep)

Replace UTBDefault with a custom map: map ports with USBToolBox in
macOS/Windows, keep the internal Bluetooth port (Realtek `0bda:c821`,
HS08 in Linux) as **Internal (255)**, stay ≤15 ports, then set
`XhciPortLimit=false` and drop UTBDefault for your `UTBMap.kext`.
Until this is done sleep/wake may be flaky and some ports may vanish.

## Expected not-working

- Internal speakers/mic/headphone jack (ESSX8336 — no macOS driver)
- No webcam detected in Linux either · Goodix fingerprint reader dead
- AirDrop/Continuity (AWDL) · Wi-Fi WPA3-only/hidden/enterprise networks
- System sleep is unproven on ADL-N eDP laptops (WhateverXe lists it
  experimental) — test and report; DisplayPort reconnection freezes are
  a known WhateverXe issue.

## Provenance of binaries

Upstream GitHub releases where available (OpenCore 1.0.8, Lilu 1.7.2,
VirtualSMC 1.3.8, WhateverXe 0.8.7, AMFIAnchor 0.1.2, BrightnessKeys,
RestrictEvents, CpuTopologyRebuild 2.0.2, WhateverXe Graphics 0.4.6).
VoodooI2C/PS2, USBToolBox, XHCI-unsupported, CpuTscSync, BlueToolFixup are
prebuilt copies of the same upstream kexts taken from a proven Alder Lake
laptop EFI repo; RTL88WiFi kexts from its own repo `Kexts/`; the Realtek BT
kext (v1.0.2) from an EFI tested with the identical `0bda:c821` combo card.
Download scripts: `download-components.py`, `download-fallbacks.py`,
`build-config.py`.
