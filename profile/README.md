# andr36oid

*Philosophy: Trying to answer the question*
> What if the cheapest handheld on the shelf ran Android, despite redditors claiming the [juice wasn't worth the squeeze](https://www.reddit.com/r/SBCGaming/s/bsPASTSKY2)?

andr36oid is a custom Android CFW for the R36S and the whole family of RK3326 clones. It is based on Android 11 (I call it 11.5 - see below) on a 5.10.272 kernel updated to the newest 2026 patches from (CIP)[https://cip-project.org/], with the UI reworked for a 640x480 console and its game controls. Many optimizations and modifications have gone into the kernel, UI and systems. Your standard arrangement of emulators that work on this chip come preinstalled, and some of them have received special attention to accelerate them specifically in an Android environment on Cortex A35 CPU cores and our Mali GPU.

Don't let old posts discourage you from trying this OS. While the start was bumpy for us, andr36oid has grown into a mature OS that I would say is worthy of consideration. I daily drive it for everything, it has been great for me. A lot of the things people usually don't like about Android-based firmware is removed, the system is snappy and boots quite fast. However, if you are a puritan or want the fastest start up possible, and never need to use Android apps or games, the other firmwares for this console and chipset are great. I personally can recommend [dArkOSen](https://github.com/djparentx/dArkOSen-R36S) by our friend @djparentx, whose efforts part of this OS, especially the kernel base, are built on. dArkOSen and similar other CFWs can run alongside ("multiboot") andr36oid.
  
We aim to support **any RK3326-based device that can boot an SD card** and at least 1GB of RAM. If yours is not yet supported, open a GitHub issue with boot files that work with any other OS. I will add support for it.
  
The R36S and the many panel and board variants of the clones boot from the same image. Only DTBs and other stuff need manual intervention.

### Install via the **[andr36oid SD flasher](https://github.com/andr36oid/andr36oid_sdflasher/releases/)**
### Read the [guides wiki](https://github.com/andr36oid/andr36oid_guides/wiki)
Install should be simple. Download the flasher, put your SD card into a USB microSD writer, and let it write the latest release. Pick the right profile for your console, and if your board is not auto-detected it walks you through choosing one. An existing andr36oid card keeps your games and settings when you update.

## Android
For all intents and purposes, this is Android 11.  
However, for the Rockchip 5.10 BSP kernel to actually work, some parts from Android 12 have been backported to Android 11.  
I personally call this Android 11.5, because much is based on technology for newer versions, but I decided to stay on 11 deliberately because it still supports nearly everything this SoC could run, but it is also much lighter on RAM than later versions.

## What works
- The R36S and it's siblings, and a large and growing list of clones from one image, with per-board panel, DTB and charging profiles
- Performance profiles and overclocking, with a low-voltage warning when a console throttles
- Kernel Tweaks: tune CPU/GPU/stick/charging behaviour per console, export and import profiles
- Custom screen refresh rates, with a safe preview and a smoothness test
- Missing or extra buttons handled per board, with a user-picked Fn stand-in and bindable extras
- Per-stick sensitivity, and RGB stick rings on the consoles that have them
- USB device modes: present the console as a keyboard, gamepad, flash drive, CD-ROM or sound card over a single USB-C cable
- eMMC install for consoles that have internal storage, with backup and restore
- Optional root with Magisk
- Hotfixes applied from the card at boot, with no reflash
- in a future release: **The Subsystem for Linux** (see below)

## andr36oid Subsystem for Linux
andr36oid is not simply a standalone operating system. It is a container platform as well. You can install many of your favourite custom firmwares alongside it:
  
- ArkOS
- dArkOS
- dArkOSRE
- dArkOSen
- ArkOS4Clones
- dArkOS4Clones
- MustardOS
- Debian with Xorg
- [...]
  
It does not matter whether these OSes support your console variant. The andr36oid kernel remains in control the entire time. As long as andr36oid runs, any of these OSes will run. It's simply preference which one you choose.  
For inputs, the kernel exposes a virtual gamepad that pretends to be a P4 R36S, which all of these options support.  
The screen is owned by the kernel, so the OS will go with whatever is presented to it. Switching between Android and a Linux subsystem OS happens in under 30 seconds. You can also start any subsystem OS on boot by default, and holding START during boot will launch you into the subsystem (or Android if you chose the subsystem to be the default).  
  
## What doesn't (yet)
- Found a bug? Tell us in GitHub issues

## Help
Running into issues? Report a problem via [GitHub issues](https://github.com/andr36oid/issue_tracker/issues) and the [clone issue tracker](https://github.com/andr36oid/clone_issue_tracker/issues), or join our [Telegram group](https://t.me/andr36oid).

Status: public releases are stable daily drivers. some features are beta and marked as such.

## Links
Official sister project to [haretic](https://github.com/haretic), a custom OS for the rabbit r1.
