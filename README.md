# Toshiba Chromebook: Linux Conversion (Swanky)

This project was about rescuing a Toshiba Chromebook 2 that had become a "paperweight" due to software limitations.
## The Problem
Even though the hardware worked fine, ChromeOS was no longer supported. Because the browser couldn't be updated, most modern websites wouldn't load properly or would throw security errors. I wanted to bypass the firmware restrictions to install a modern Linux OS and make the hardware useful again.

## Hardware & Constraints
- **Device:** Toshiba Chromebook 2 (Swanky, 2014)
- **Specs:** Intel Bay Trail CPU, 2GB RAM, 16GB eMMC
- **Status:** End-of-Life (No official updates)

## What I Did
- **Hardware Modification:** Disassembled the device to disable physical write-protection.
- **Firmware Flash:** Installed custom UEFI firmware (MrChromebox) to allow booting a standard OS.
- **OS Deployment:** Installed **Lubuntu** to maximize the limited 2GB of RAM and 16GB of storage.
- **Post-Install Tuning:** Resolved boot behavior issues and optimized background processes for low-memory stability.

## The "Copper Sticker" Wall
Standard guides suggest that removing the physical Write-Protect (WP) screw is enough to unlock the firmware. In my case, WP remained enabled even after the screw was gone and the motherboard shield was insulated. 

**The Discovery:** I found a copper sticker around the screw hole that was still completing the circuit and maintaining the write-protect ground. I had to manually remove the copper sticker with a toothpick to break the connection. Once cleared, the firmware flash was successful.

## What I Learned
- **Physical Troubleshooting:** I learned that hardware "switches" aren't always just screws; conductive stickers or grounding points can maintain a state even when a component is removed.
- **Resource Constraints:** Working with 2GB of RAM showed me exactly how much impact browser sandboxing and background services have on system snappiness.
- **Legacy Support:** Repurposing "unsupported" hardware is possible, but it requires understanding the bootloader/firmware layer before you even touch the OS.

## Current Status
The project was successful. By replacing the locked-down ChromeOS with a lightweight Linux environment, the device can once again browse the modern web and serve as a stable terminal for lab testing. It went from an unsupported "paperweight" to a functional secondary machine.
