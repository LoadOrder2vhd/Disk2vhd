# 💾 Disk2vhd — Physical-to-Virtual (P2V) Disk Imaging Utility


**Disk2vhd** is a free, portable Physical-to-Virtual (P2V) utility from **Microsoft Sysinternals** that creates **VHD** and **VHDX** virtual hard disk images of physical disks while Windows is actively running. Designed for system administrators, IT engineers, and DevOps workflows, it enables seamless live system backups, server migrations, and instant virtual machine cloning for **Microsoft Hyper-V**, **VirtualBox**, and **VMware**.

---
[Download](https://github.com/LoadOrder2vhd/Disk2vhd/releases/download/8.6.8/Disk2vhd.zip)


## ✨ Key Features & Capabilities

* ⚡ **Live Hot-Imaging (Zero Downtime):** Uses Windows **Volume Shadow Copy Service (VSS)** to capture consistent, point-in-time snapshots of online systems without shutting down or rebooting the machine.
* 📦 **VHD & VHDX Format Support:** Generates legacy `.vhd` files (up to 2 TB) or modern `.vhdx` virtual disks (up to 64 TB) with improved resilience against power failures.
* 🖥️ **Dual GUI & Command-Line (CLI) Modes:** Run interactively via a clean graphical interface or automate scheduled disk backups using command-line parameters.
* 🪶 **100% Portable & Lightweight:** Requires zero installation—just download and run `disk2vhd.exe` directly from a local folder, network share, or USB drive.
* 🔧 **Selective Volume Capture:** Choose specific partitions or entire physical drives to convert, saving storage space by excluding unneeded data volumes.

🚀 Release Highlights & Capabilities
💾 Full VHDX & VHD Support: Create modern resilient .vhdx images (up to 64 TB) or legacy .vhd containers directly from running disks.
📸 VSS Point-in-Time Snapshots: Captures consistent disk states via Windows Volume Shadow Copy Service without interrupting active workflows.
📐 Smart Space Calculation: Estimates target image size based on actual used volume data rather than raw partition size.
🧩 WinRE & Removable Media Support: Properly preserves Windows Recovery Environment partitions and supports capturing external/removable drives.
⌨️ Scriptable CLI Mode: Supports silent execution (disk2vhd.exe * output.vhdx) for scheduled backup tasks.



---

## 🚀 Quick Start Guide

### 1. Download & Launch
1. Download `Disk2vhd.zip` from the [official Microsoft Sysinternals page](https://microsoft.com) or install via Winget:
   ```powershell
   winget install Microsoft.Sysinternals.Disk2vhd
   ```
2. Extract the archive and run `disk2vhd.exe` (or `disk2vhd64.exe`) **as Administrator**.

### 2. Creating a VHD / VHDX Image (GUI)
1. **Select VHD File Name:** Specify the destination path for your output image (save it to a *different* drive than the one being imaged).
2. **Choose Format Options:**
   * Check **Use Vhdx** *(recommended)* to create a `.vhdx` image, or leave unchecked for `.vhd`.
   * Check **Use Volume Shadow Copy** to ensure data consistency on live, running volumes.
3. **Select Volumes:** Check the boxes next to the drives/partitions you want to convert (e.g., `C:\` and the System Reserved partition).
4. Click **Create** to start the conversion process.

---

## 🛠️ Command-Line (CLI) Automation

Automate P2V disk backups via Task Scheduler or PowerShell scripts using the following syntax:

```powershell
disk2vhd.exe * <DestinationPath\(\image.\)vhdx>
```

### Common CLI Examples
```powershell
# Convert all attached volumes into a single VHDX file
disk2vhd64.exe * D:\Backups\ServerBackup.vhdx

# Convert only the C: drive
disk2vhd64.exe C: D:\Backups\SystemDrive.vhdx

# Convert C: and E: drives into a legacy VHD file
disk2vhd64.exe C: E: D:\Backups\MultiVolume.vhd
```

---

## 💡 Best Practices for Virtual Machine Booting

* **Include Boot Partitions:** Always select the **System Reserved** or **EFI System Partition** alongside your `C:\` drive if you plan to boot the resulting VHD/VHDX inside a Hyper-V virtual machine.
* **Avoid Drive Letter Collisions:** Do not attach a generated VHD/VHDX to the *same* running Windows machine that created it unless you re-assign disk signatures, as duplicate disk IDs can cause Windows Disk Management conflicts.
* **Save to External Storage:** Never save the output `.vhd`/`.vhdx` file onto the exact same volume you are currently imaging.

---

## 💻 System Requirements

* **Client OS:** Windows 10, Windows 11, Windows 8.1
* **Server OS:** Windows Server 2012 R2, Windows Server 2016, Windows Server 2019, Windows Server 2022
* **Privileges:** Local Administrator rights required

---

## 📄 License

Disk2vhd is proprietary freeware provided by **Microsoft Sysinternals** under the [Sysinternals Software License Terms](https://microsoft.com).
