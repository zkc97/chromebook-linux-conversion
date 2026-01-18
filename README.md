# Toshiba Chromebook Linux Conversion

## Project Summary
This project involved converting an end-of-life Toshiba Chromebook from
ChromeOS to Linux. The goal was to repurpose unsupported hardware and gain
hands-on experience working with firmware restrictions, boot behavior, and
Linux on low-resource systems.

---

## Hardware & Constraints
- Toshiba Chromebook 2 (Swanky board, circa 2014)
- Intel Bay Trail CPU
- 2 GB RAM
- 16 GB internal eMMC storage
- ChromeOS no longer supported on this device

Due to the limited memory, storage, and Chromebook firmware restrictions,
this was not a straightforward Linux install.

---

## What I Did
- Opened the device and disabled Chromebook firmware write protection
- Installed custom firmware to allow booting a non-ChromeOS operating system
- Chose and installed **Lubuntu** because the device only has 2 GB of RAM and
  16 GB of internal storage
-  Worked through post-install issues related to boot behavior, system
  stability, and browser sandboxing

---

## Outcome
The Chromebook now runs Linux reliably for learning and basic lab use.
Performance is limited by the hardware, but the system is stable and usable
given the constraints of the device.

---

## Key Takeaways
- Chromebook write protection is not always resolved by screw removal alone
- Some models use conductive grounding that can keep write protection enabled
- Low-RAM systems make browser sandboxing and background processes much more
  noticeable
- Firmware-level issues often require physical inspection, not just software
  changes

---

## Why This Project Matters
This project provided practical experience with:
- Hardware disassembly and inspection
- Firmware and bootloader limitations
- Linux installation on unsupported hardware
- Troubleshooting outside of step-by-step documentation
