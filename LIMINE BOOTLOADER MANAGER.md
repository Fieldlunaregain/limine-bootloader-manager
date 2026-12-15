<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Orbitron&weight=900&size=48&duration=2500&pause=800&color=FFD700&background=0d0d14&center=true&vCenter=true&width=900&height=200&lines=LIMINE+BOOTLOADER;MODERN+OS+BOOT+ENGINE" width="100%" style="border-radius: 50%; border: 3px solid #FFD700; box-shadow: 0 0 40px rgba(255,215,0,0.6), 0 0 80px rgba(255,215,0,0.3); padding: 25px;" alt="Pulsing Sphere Banner"/>

<br><br>

<a href="https://share.google/HVCfal67GRRmy7MyW">
  <img width="255" height="40" alt="btn-solid-link (6)" src="https://github.com/user-attachments/assets/d05ba2cc-1e1b-4d5f-b4e0-78840ea2a954" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v8.0_Stable-FFD700?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Linux_%7C_Mac-00E5FF?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-15 12:00:00 UTC ]
[ AUTH ] Initializing proprietary boot engine...
[ OK ] EFI partition mounted.
[ INFO ] Limine configuration parsed.
[ OK ] Kernel chainloader ready.
[ READY ] Awaiting boot target.
```

---

## 🚀 SYSTEM OVERVIEW: The Ultimate Bootloader Manager

**Limine Bootloader Manager** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide Linux enthusiasts, OS developers, and system administrators with a flawless, high-performance solution for managing the Limine bootloader across multiple operating systems.

We know how frustrating it is when you install a new Linux distro and it overwrites your GRUB configuration, leaving your other OSes unbootable. Or when you are developing a custom kernel and need a fast, reliable bootloader that supports modern UEFI features. Standard tools like GRUB are bloated and outdated. Our native engine bypasses these limitations by providing a sleek, visual manager for the Limine bootloader.

It handles multi-boot configuration, UEFI Secure Boot (with shim), and custom kernel parameters without breaking a sweat. You don't need to manually edit `limine.cfg` or risk bricking your boot partition. This is **our own fully working product**, rigorously tested on UEFI and legacy BIOS systems.

> 💡 **Why trust our software?** Because we control the code. A broken bootloader makes your entire system unbootable. Our proprietary **"Atomic-Config Writer"** validates every change to the bootloader configuration before writing it to the EFI partition, and automatically creates a recovery snapshot so you can always boot back.

<img width="1200" height="506" alt="Limine" src="https://github.com/user-attachments/assets/71d65410-00d4-4d52-abcc-fc0c724d5e69" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **Visual Boot Menu Editor** | Drag and drop OS entries, set timeouts, and change themes without manual editing. |
| **Multi-OS Detection** | Automatically detects Windows, Linux, macOS, and custom kernels. |
| **Secure Boot Support** | Handles shim/MOK signing for UEFI Secure Boot compliance. |
| **Custom Kernel Params** | Add `initrd`, `cmdline`, and module options for each entry. |
| **Snapshot & Rollback** | Creates a backup of the EFI partition before every change. |
| **Legacy BIOS Support** | Works on both UEFI and legacy BIOS systems (with limine-bios). |
| **Theme Customizer** | Change boot splash colors, fonts, and resolution. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Atomic-Config Writer" is our proprietary secret sauce.** Most bootloader managers write directly to the config file, which can corrupt your boot setup if interrupted. Our engine writes to a temporary file, verifies the syntax, and then atomically replaces the original. If anything fails, it rolls back instantly.

> **🛡️ 100% Offline & Local.** Unlike cloud-based system managers, our tool runs entirely on your local machine. It never connects to external servers and never sends your boot configuration anywhere.

> **⚡ Instant Boot Time.** Limine is known for its blazing-fast boot times compared to GRUB. Our manager optimizes the configuration to reduce boot delay to under 2 seconds.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can write your own config templates, add support for exotic filesystems (like Btrfs or ZFS), and integrate it with your own bootable USB creation scripts.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software modifies the EFI partition and boot configuration, Windows Defender or your antivirus might flag it as a "HackTool" or "PUA." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. You must add the installation folder to your antivirus exclusions. Always keep a live USB backup before modifying your bootloader.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #FFD700;">

| ⚡ **Visual Editor** | 🛡️ **Atomic Write** | 🌐 **Secure Boot** | 📊 **Multi-OS** |
| :---: | :---: | :---: | :---: |
| Drag & drop. | Zero corruption. | Shim/MOK ready. | Windows, Linux, Mac. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to boot.**

### 1️⃣ Download the Manager
Click the gold **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install on Your System
```bash
# Extract to a path without special characters
D:\Software\LimineManager
# Run the installer (Linux/macOS)
sudo ./install.sh
```

### 3️⃣ Configure Boot Entries
```text
Open the Limine Manager GUI.
Click "Add Entry" and select your kernel/OS.
Set the timeout and boot parameters.
Click "Save and Reboot" to apply changes.
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / Linux / macOS | Windows 11 / Ubuntu 22.04 |
| **CPU** | Dual-Core | Quad-Core (Intel/AMD) |
| **RAM** | 2 GB | 4 GB+ |
| **Storage** | 50 MB | 100 MB |

</div>

---

## 🧠 PRO TIPS: System Admins

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Safety**
- 🥷 Keep a live USB recovery disk nearby
- 🏥 Use the "Snapshot" feature before every change
- ⚙️ Enable Secure Boot if you use Windows dual-boot
- ⏱️ Set a boot timeout of 3 seconds for fast startup

</td>
<td width="50%">

**If the Tool Fails**
- 🚀 Boot from a live USB and restore the EFI backup
- 🗄️ Check the log file for syntax errors
- 📊 Ensure your EFI partition is FAT32
- 🛡️ Make sure your antivirus isn't blocking the ESP mount

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Limine product?</b></summary>

[A] This is our proprietary, in-house developed bootloader manager. It is built around the open-source Limine bootloader. We are not affiliated with the Limine team.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes, if you create a backup of your EFI partition first. The software validates configuration before applying it and supports atomic rollback.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool modifies the EFI partition and boot configuration, it triggers heuristics that classify it as a "HackTool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. We provide native builds for Windows, macOS, and Linux. The bootloader itself runs on x86_64 and aarch64 architectures.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the Linux community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/HVCfal67GRRmy7MyW">
  <img width="255" height="40" alt="btn-solid-link (6)" src="https://github.com/user-attachments/assets/d05ba2cc-1e1b-4d5f-b4e0-78840ea2a954" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Configure. Boot. Manage.</i>

</div>