# insider-data-exfiltration-forensics-lab

## Overview

This project simulates a digital forensic investigation involving suspected insider data exfiltration within a controlled virtual environment.

The objective of this lab is to demonstrate forensic disk acquisition, bitstream imaging using `dd`, hash verification, and storage-level analysis of a removable device used to exfiltrate sensitive files.

---

## Objectives

- Simulate insider data exfiltration activity
- Perform raw disk imaging using `dd`
- Validate forensic integrity using SHA-256 hashing
- Analyze storage artifacts at the file system level
- Document investigative methodology professionally

---

## Lab Environment

- Ubuntu Virtual Machine (Suspect System)
- Secondary Virtual Disk (Simulated USB)
- Linux command-line forensic utilities

---

## Tools Used

- `dd`
- `sha256sum`
- `lsblk`
- `mkfs.ext4`
- `mount`
- `umount`

---

## Methodology Summary

1. Created confidential files in a simulated employee directory.
2. Attached and formatted a secondary virtual disk.
3. Copied sensitive files to the removable device.
4. Deleted original files to simulate concealment.
5. Unmounted the device to preserve state.
6. Acquired a bitstream image using:

```bash
sudo dd if=/dev/sdb of=employee_usb.img bs=4M status=progress conv=noerror,sync
