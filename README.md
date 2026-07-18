# Linux-Hibernate-Resume


---- 
## Overview

This repo documents the process of enabling suspend-to-disk (hibernation) on Fedora, where it isn't configured out of the box. It covers the manual steps required — swap partition expansion, kernel resume parameter, and initramfs rebuild — with the eventual goal of scripting the setup for repeatable use across machines.

## Contents

| File | Description | Status |
|---|---|---|
| [Manual-Enable-Hibernation.md](./Manual-Enable-Hibernation.md) | Step-by-step manual walkthrough of the hibernation setup process, including swap partitioning, GRUB resume configuration, and a documented AMD GPU resume limitation | ✅ Completed |
| `Enable-Hibernation.sh`  | Automation script to apply the setup end-to-end | ⏳ Not started |


## What's Covered

- Swap partition sizing/expansion requirements for hibernation
- Locating and setting the `resume=UUID=` kernel parameter in GRUB
- Rebuilding the initramfs with `dracut` to include the resume hook
- Verifying hibernation works (`systemctl hibernate`) and troubleshooting common failure points

## Status

Actively being documented. The manual writeup is in progress; the shell script for full automation hasn't been started yet. This README will be updated as each piece lands.

---

Copyright © 2026 Usman Olanrewaju. All rights reserved. Licensed under the [MIT License](./LICENSE).

