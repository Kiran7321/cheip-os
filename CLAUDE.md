# Cheip OS port: Samsung Galaxy A12 (SM-A125F/DS, MT6765)

Porting Cheip OS to this phone. Background and findings so far:
[research/samsung-a125f-notes.md](research/samsung-a125f-notes.md).

Status: bootloader unlocked by the user and confirmed via adb
(verifiedbootstate=orange, flash.locked=0, vbmeta.device_state=unlocked).
Stock boot.img and devicetree extracted and analyzed from the official
A125FXXS6CXJ1 firmware -- see research/samsung-a125f-notes.md for the full
hardware picture (PMIC MT6357, GPU is PowerVR/RGX, eMMC via mediatek,msdc,
WiFi/BT via mediatek,mt6765-consys). Nothing has been flashed to the phone
yet.

devices/samsung-a125f/ now has a first draft: deviceinfo, device.json
(passes tools/device_check.py), and kernel/0001-arm64-mediatek-add-mt6765-
samsung-a125f-devicetree.patch -- a first devicetree based on
evilMyQueen/linux-mt6765 (mt6765-devel), applies cleanly, UNTESTED on
hardware. TODOs are marked directly in the patch/dts file: UART console
pins, eMMC/SD pinmux, USB pinmux, DSI panel, touch IC wiring, power/volume
keys. device.json's "maintainer" field is a placeholder
("TODO-your-github-username") -- fill in before any real PR.

Blocked on: a working Linux environment to actually build/test any of
this (pmbootstrap and kernel builds don't run on macOS). Attempted a local
QEMU+Ubuntu VM via Homebrew (qemu/dtc/lz4) -- this Mac is an old Intel
machine on macOS 12.7.6 (Monterey), Homebrew's "Tier 3" there, so most
packages have no precompiled bottle and build from source; qemu pulls in
a from-source LLVM/cmake build that is taking a very long time. Multipass
is not an option (requires macOS Sonoma+). Next session: check whether
that build finished, or reconsider the VM approach entirely (see chat for
options discussed).

Device specifics confirmed via adb:
- Model SM-A125F, product a12nnxx, device codename `a12`
- Build fingerprint: samsung/a12nnxx/a12:12/SP1A.210812.016/A125FXXS6CXJ1:user/release-keys
- Android 12, security patch 2024-10-01
- CSC (region): XSA
- arm64-v8a, hardware mt6765

## Rules (from the project's own docs/PORTING.md, "Rules for the agent")

- Never run `fastboot flash`, `fastboot erase`, `heimdall flash`, `dd`, or
  any command that writes to the phone's internal storage without asking
  first and explaining exactly what it does.
- Keep any partition backup off the phone (on this Mac, under
  `dump/backups/`) and never touch it once made.
- One change per boot: when testing a kernel/devicetree change on the
  device, change one thing, flash, reboot, read logs — so a broken boot
  points at exactly one change.
- A driver that can crash the boot goes behind a module parameter, off by
  default.
- No vendor blobs (firmware, proprietary binaries) committed to git. GPL
  kernel source and our own notes/patches are fine.
- No device-specific checks in `shell/`; device differences belong in
  `devices/<codename>/`.

## Known hard constraints for this device

- SoC is MediaTek MT6765 (Helio P35), not the Snapdragon family Cheip OS
  usually targets. `lk2nd` (the usual boot-chain tool) doesn't support
  MediaTek at all — boot flow has to go through Samsung Download Mode
  instead (Odin/heimdall), not fastboot-based lk2nd chainloading.
- No real Mesa/DRM GPU driver exists for this SoC's PowerVR GE8320 GPU
  anywhere in the community. Plan is software rendering first
  (`slint/renderer-software`); GPU accel is a stretch goal, not a
  requirement for a working port.
- Working codename until confirmed otherwise in pmaports: `samsung-a125f`.
