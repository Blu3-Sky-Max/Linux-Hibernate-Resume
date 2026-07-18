# Enabling Hibernation on a Btrfs / GRUB2 Linux System

**Author:** Usman Opeyemi Olanrewaju (Blu3-Sky)

**Date:** 2026/07/06


**Environment:** Fedora (Btrfs root, GRUB2, AMD Ryzen AI 9 HX 370 / Framework 13 AMD)


**Focus:** Carving a disk-backed swap partition out of an existing Btrfs pool to satisfy hibernation's swap-size requirement, wiring it into GRUB's resume path, and documenting a known AMD GPU driver limitation encountered during testing.

**modify:** 2026/07/18 

--- 

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites & Verification](#2-prerequisites--verification)
3. [Creating Swap Capacity from the Btrfs Pool](#3-creating-swap-capacity-from-the-btrfs-pool)
4. [Configuring the New Swap Partition](#4-configuring-the-new-swap-partition)
5. [Enabling Kernel Resume Support](#5-enabling-kernel-resume-support)
6. [Known Limitations: AMD GPU Hibernation Resume Failures](#6-known-limitations-amd-gpu-hibernation-resume-failures)
7. [Key Takeaways](#7-key-takeaways)

--- 

## 1. Overview

Modern Linux distributions increasingly default to `zram` (compressed, RAM-backed swap) instead of a disk-backed swap partition. This is a reasonable default for day-to-day performance, but it silently breaks **hibernation** (`systemctl hibernate`): the kernel needs to write the entire contents of RAM to a durable block device *before* power is cut, and a RAM-backed swap device cannot survive that power-off.

 This document records the full path taken to enable hibernation on a laptop with a large Btrfs root pool andno pre-existing disk-backed swap: shrinking the Btrfs filesystem and its partition to free space, carving a new swap partition from that freed space, wiring it into `/etc/fstab` and GRUB, and the AMD GPU driver limitation discovered during resume testing.


## 2. Prerequisites & Verification

### 2.1 Check Memory and Swap Size

Hibernation requires swap **greater than or equal to** total system
memory. Verify both with `free -h`:

```bash
$ free -h 
               total        used        free      shared  buff/cache   available
Mem:            30Gi        21Gi       1.2Gi       1.6Gi       9.0Gi       8.7Gi
Swap:          8.0Gi          0B       8.0Gi
```
> The swap is less then the memory then the hibernation is not possible. until
> that gap is closed, regardless of how much free disk space exists  elsewhere on the system.
 
### 2.2 Understanding the Hibernate Failure

With insufficient swap, `systemctl hibernate` fails immediately with a
clear, if terse, error:

```bash 
$ sudo systemctl hibernate 
[sudo] password for blue: 
Call to Hibernate failed: Not enough suitable swap space for hibernation available on compatible block devices and file systems
``` 
> Note: if swap is greater or equal to the memory it will work out of box. 



## 3. Creating Swap Capacity from the Btrfs Pool

### 3.1 Identify Available Disks

```bash

$ lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
zram0       251:0    0    8G  0 disk [SWAP]
nvme0n1     259:0    0  1.8T  0 disk 
├─nvme0n1p1 259:1    0  600M  0 part /boot/efi
├─nvme0n1p2 259:2    0    2G  0 part /boot
└─nvme0n1p3 259:3    0  1.8T  0 part /home
                                     /
```

> I'm taking from my `nvme0nlp3` since it has meaningful free space, the boot partitions are intentionally small and untouched.


### 3.2 Inspect the Target Partition

```bash
$ lsblk -f /dev/nvme0n1p3
NAME      FSTYPE FSVER LABEL  UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1p3 btrfs        fedora 8fd58d3e-43b2-4a53-ae89-ef090b504d9c    1.5T    19% /home
                                                                                  /
```

The `fstab` entries for this device can also be reviewed directly:


```bash
$ sudo vi /etc/fstab

```  
### 3.3 Check Current Btrfs Usage

Always confirm actual usage before shrinking — shrinking below the
used amount will fail or corrupt the filesystem.


```bash 
$ sudo btrfs filesystem usage /
Overall:
    Device size:		   1.82TiB
    Device allocated:		 368.02GiB
    Device unallocated:		   1.46TiB
    Device missing:		     0.00B
    Device slack:		     0.00B
    Used:			 359.55GiB
    Free (estimated):		   1.46TiB	(min: 753.08GiB)
    Free (statfs, df):		   1.46TiB
    Data ratio:			      1.00
    Metadata ratio:		      2.00
    Global reserve:		 412.70MiB	(used: 0.00B)
    Multiple profiles:		        no

Data,single: Size:364.01GiB, Used:357.13GiB (98.11%)
   /dev/nvme0n1p3	 364.01GiB

Metadata,DUP: Size:2.00GiB, Used:1.21GiB (60.42%)
   /dev/nvme0n1p3	   4.00GiB

System,DUP: Size:8.00MiB, Used:64.00KiB (0.78%)
   /dev/nvme0n1p3	  16.00MiB

Unallocated:
   /dev/nvme0n1p3	   1.46TiB
``` 

### 3.4 Shrink the Btrfs Filesystem
Shrink the **filesystem** before touching the **partition table**. Btrfs must compact its data into a smalle
region first; resizing the partition out from under an unshrunk filesystem risks corruption.

```bash 
$ sudo btrfs filesystem resize -40G / 
Resize device id 1 (/dev/nvme0n1p3) from 1.82TiB to 1.78TiB
```

> I reduce the size by 40G(depend on what you need/ memory) . Do this before touching the partition table — btrfs needs to compact its data into a smaller area first, or you'll corrupt the filesystem. 

#### 3.4.1 Verify the new size:

```bash 
$ sudo btrfs filesystem usage /
Overall:
    Device size:		   1.78TiB
    Device allocated:		 368.02GiB
    Device unallocated:		   1.42TiB
    Device missing:		     0.00B
    Device slack:		  40.00GiB
    Used:			 359.50GiB
    Free (estimated):		   1.42TiB	(min: 733.13GiB)
    Free (statfs, df):		   1.42TiB
    Data ratio:			      1.00
    Metadata ratio:		      2.00
    Global reserve:		 412.70MiB	(used: 0.00B)
    Multiple profiles:		        no

Data,single: Size:364.01GiB, Used:357.08GiB (98.10%)
   /dev/nvme0n1p3	 364.01GiB

Metadata,DUP: Size:2.00GiB, Used:1.21GiB (60.41%)
   /dev/nvme0n1p3	   4.00GiB

System,DUP: Size:8.00MiB, Used:64.00KiB (0.78%)
   /dev/nvme0n1p3	  16.00MiB

Unallocated:
   /dev/nvme0n1p3	   1.42TiB
```

### 3.5 Shrink the Partition to Match

With the filesystem safely compacted, shrink the partition boundary to match using `parted`. This is a **resize**, not a delete-and-recreate — partition 3 and its data remain intact throughout.

#### 3.5.1 print: 
```bash 
$ sudo parted /dev/nvme0n1
Place your finger on the fingerprint reader
GNU Parted 3.6
Using /dev/nvme0n1
Welcome to GNU Parted! Type 'help' to view a list of commands.
(parted) print
Model: Samsung SSD 990 PRO 2TB (nvme)
Disk /dev/nvme0n1: 2000GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name                  Flags
 1      1049kB  630MB   629MB   fat32        EFI System Partition  boot, esp
 2      630MB   2778MB  2147MB  ext4                               bls_boot
 3      2778MB  2000GB  1998GB  btrfs
 
```
#### 3.5.2 Resize 
```bash 
(parted) resizepart 3 1962GB
Warning: Partition /dev/nvme0n1p3 is being used. Are you sure you want to continue?
Yes/No? Yes                                                               
Warning: Shrinking a partition can cause data loss, are you sure you want to continue?
Yes/No? Yes                                                               
(parted)                                                                  

```

> Important: the partition must be at least as large as the filesystem, ideally slightly larger — never smaller, or you risk corrupting btrfs. So add a small safety buffer (4GB is plenty); A few GB of buffer above the filesystem's actual footprint avoids ever landing exactly on the boundary.

#### 3.5.3  Verify 
```bash 
(parted) print                                                            
Model: Samsung SSD 990 PRO 2TB (nvme)
Disk /dev/nvme0n1: 2000GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name                  Flags
 1      1049kB  630MB   629MB   fat32        EFI System Partition  boot, esp
 2      630MB   2778MB  2147MB  ext4                               bls_boot
 3      2778MB  1962GB  1959GB  btrfs
```


### 3.6 Create the New Partition

With space freed at the end of the disk, create a new partition in it:

```bash 
 (parted) mkpart                                                           
Partition name?  []? primary                                              
File system type?  [ext2]?                                                
Start? 1962GB
End? 2000GB 
(parted) print                                                            
Model: Samsung SSD 990 PRO 2TB (nvme)
Disk /dev/nvme0n1: 2000GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name                  Flags
 1      1049kB  630MB   629MB   fat32        EFI System Partition  boot, esp
 2      630MB   2778MB  2147MB  ext4                               bls_boot
 3      2778MB  1962GB  1959GB  btrfs
 4      1962GB  2000GB  38.4GB  ext2         primary

(parted) quit                                                             
Information: You may need to update /etc/fstab.

``` 

### 3.7 Verify with lsblk

```bash 
$ lsblk 
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
zram0       251:0    0    8G  0 disk [SWAP]
nvme0n1     259:0    0  1.8T  0 disk 
├─nvme0n1p1 259:1    0  600M  0 part /boot/efi
├─nvme0n1p2 259:2    0    2G  0 part /boot
├─nvme0n1p3 259:3    0  1.8T  0 part /home
│                                    /
└─nvme0n1p4 259:4    0 35.8G  0 part 
``` 

> A new, unformatted partition (`nvme0n1p4`) is now available.

 
## 4. Configuring the New Swap Partition

### 4.1 Format as Swap

```bash 
$ sudo mkswap -L Framework-Swap /dev/nvme0n1p4 
Setting up swapspace version 1, size = 35.8 GiB (38397800448 bytes)
LABEL=Framework-Swap, UUID=2e5a8940-67b2-443c-8296-6e970bc30759
``` 

### 4.2 Add to /etc/fstab
```bash
$ sudo vi /etc/fstab 
```
Add:
``` 
UUID=2e5a8940-67b2-443c-8296-6e970bc30759 swap swap pri=1,nofail 0 0
```

### 4.3 Activate and Verify

```bash 
$ sudo swapon -a 
``` 
### 4.3.1  Verify

```bash
$ lsblk -f /dev/nvme0n1p4
NAME FSTYPE FSVER LABEL          UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1p4
     swap   1     Framework-Swap 2e5a8940-67b2-443c-8296-6e970bc30759                [SWAP]

```

```bash 
$ free -h 
               total        used        free      shared  buff/cache   available
Mem:            30Gi       7.9Gi        16Gi       425Mi       7.2Gi        22Gi
Swap:           43Gi          0B        43Gi
```

> Swap (43Gi combined) now exceeds memory (30Gi); Swap size is greater than memory `Mem` 

## 5. Enabling Kernel Resume Support

Having enough swap is necessary but not sufficient. The kernel also
needs to know **where** to look for the hibernation image at boot
time, via the `resume=` kernel parameter.

### 5.1 Edit GRUB Configuration


```bash 
$ vi /etc/default/grub
```

Change Line: 
```bash 
GRUB_CMDLINE_LINUX="rhgb quiet "
```
To: 
```bash
GRUB_CMDLINE_LINUX="rhgb quiet resume=UUID=2e5a8940-67b2-443c-8296-6e970bc30759 "
```

> The UUID here must match the swap partition's UUID exactly 

### 5.2 Regenerate GRUB Config and Initramfs
Both steps are required — editing `/etc/default/grub` alone has no effect until the actual boot config and initramfs are rebuilt.
```bash 
$ sudo grub2-mkconfig -o /boot/grub2/grub.cfg 
Generating grub configuration file ...
Adding boot menu entry for UEFI Firmware Settings ...
done
```

```bash 
$ sudo dracut -f 
dracut[W]: If you need to use bluetooth, please include it explicitly.
dracut[W]: If you need to use bluetooth, please include it explicitly.
```

### 5.3 Test Hibernation

```bash 
$ sudo systemctl hibernate -i 
```


****At this point the machine should power off cleanly and, on the next power-on, restore the previous session from disk rather than booting fresh. ****


> See Section 6 for a driver-level caveat encountered during testing on this specific hardware.


## 6. Known Limitations: AMD GPU Hibernation Resume Failures

### 6.1 The Issue

On systems using AMD's RDNA3/RDNA3.5 integrated GPUs (including the Ryzen AI 9 HX 370's `gfx1150` iGPU), hibernation resume sometimes fail at the graphics driver level even whenthe hibernation image itself is written and restored correctly by the kernel.

**Symptom:** after a successful `systemctl hibernate` and subsequent power-on, the display intermittently shows static/garbled noise instead of resuming the desktop session normally. This does not happen every cycle. See Section 6.5 for observed frequency.

### 6.2 Root Cause

Confirmed via the previous boot's journal:

```bash
$ journalctl -b -1 | grep -i -E "resume|hibernat"
```

```
Jul 18 10:04:46 Sky.Usman.O.Olanrewaju kernel: amdgpu 0000:c1:00.0: resume of IP block <gfx_v11_0> failed -110
Jul 18 10:04:46 Sky.Usman.O.Olanrewaju kernel: amdgpu 0000:c1:00.0: amdgpu_device_ip_resume failed (-110).
Jul 18 10:04:46 Sky.Usman.O.Olanrewaju kernel: PM: hibernation: Basic memory bitmaps freed
Jul 18 10:04:46 Sky.Usman.O.Olanrewaju kernel: efivarfs: removing variable HibernateLocation-8cf2644b-4b0b-428f-9387-6d876050dc67
Jul 18 10:04:46 Sky.Usman.O.Olanrewaju kernel: PM: hibernation: hibernation exit

```


`-110` corresponds to `-ETIMEDOUT`. The kernel's hibernation subsystem completes successfully (`hibernation exit` is logged), but the `amdgpu` driver's graphics IP block (`gfx_v11_0`) times out while reinitializing hardware state during resume.

> This is **not** a misconfiguration. `resume=UUID=...`, `/etc/fstab`, and the swap partition itself all function as intended — the kernel locates and restores the hibernation image correctly. The failure  is isolated entirely to the GPU driver's resume path.

### 6.3 Why This Happens

The `amdgpu` kernel driver's support for hibernation (ACPI S4) has historically lagged behind its support forsuspend-to-RAM (S3/s2idle) across most AMD GPU generations — documented in upstream bug trackers going back to `gfx_v7_0` and `gfx_v9_0` hardware, not just recent chips.

RDNA3.5 ("Strix Point") silicon, used in the Ryzen AI 300 series, compounds this: it is new enough that upstream kernel support is still actively maturing, and hibernation resume is one of the less-tested code paths compared to everyday suspend, display, and compute workloads.

### 6.4 Observed Self-Recovery Behavior
In one test, the kernel's own GPU reset mechanism recovered after the initial resume failure, with no user intervention:

```bash 
Jul 18 10:04:46 Sky.Usman.O.Olanrewaju kernel: amdgpu 0000:c1:00.0: amdgpu_device_ip_resume failed (-110).
Jul 18 10:05:12 Sky.Usman.O.Olanrewaju kernel: amdgpu 0000:c1:00.0: GPU reset succeeded, trying to resume
Jul 18 10:05:24 Sky.Usman.O.Olanrewaju kernel: amdgpu 0000:c1:00.0: SMU is resumed successfully!
``` 
### 6.5 Real-World Reliability

After roughly one week of regular use following the setup in this document, hibernation succeeds the majorityof the time, with intermittent resume failures matching the `gfx_v11_0` timeout in Section 6.2.

> Informal observation, not a controlled measurement: resume fails  on the order of one attempt in several — the exact ratio has not been tracked precisely. The pattern appears intermittent rather than triggered by anyspecific precondition identified so far (e.g., uptime before hibernating, running applications, or battery
(level).

This intermittency is consistent with a race-condition-style timing bug in the driver's resume sequence — which upstream reports describe similarly, rather than a deterministic failure that would point to a specific misconfiguration in this setup.

**Open question for future observation:** whether failures correlate with any of the following, which have not yet been isolated:
- Time spent in the hibernated state
- Battery charge level at hibernate time
- Whether GPU-intensive applications were running before hibernating
- Whether the device was plugged into AC power or running on battery when hibernating

### 6.6 Practical Guidance

- **Suspend-to-RAM (`s2idle`)** is expected to remain reliable on this
  hardware; this limitation is specific to the S4 hibernate path.
- **Before hard power-off:** if hibernation resume shows a garbled
  screen, wait 20–30 seconds for the driver's internal GPU reset to
  potentially recover it.
- **After kernel updates:** re-check for this exact error signature to
  confirm whether upstream fixes have landed:
  ```bash
  $ journalctl -b -1 | grep "gfx_v11_0"
  ```


## 7. Key Takeaways

- Hibernation requires swap ≥ total RAM — `zram`-only defaults on
  modern distros will not satisfy this, since compressed RAM-backed
  swap cannot survive a power cycle.
- Btrfs filesystems must be shrunk **before** their partitions;
  reversing that order risks corruption.
- A partition backing a filesystem must always be sized **at or
  above** the filesystem's actual footprint, never below.
- `resume=UUID=...` must point at the swap device's UUID, and both
  `grub2-mkconfig` and `dracut -f` must be re-run for the change to
  take effect.
- A working `resume=` configuration and sufficient swap are necessary
  but not sufficient — driver-level resume support (in this case,
  `amdgpu` on RDNA3.5 hardware) is a separate, currently immature
  dependency outside the scope of user configuration.
                                                                                           446,1         Bot
