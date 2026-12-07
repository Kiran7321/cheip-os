# Samsung Galaxy A12 (SM-A125F/DS, MT6765) — Cheip OS port: feasibility notes

Working codename (unofficial, pending pmaports/postmarketOS confirmation): `samsung-a125f`

## Confirmed progress log

- **Bootloader unlocked** on the physical unit (XSA/Australia region, build
  A125FXXS6CXJ1, Android 12). Verified via adb:
  `verifiedbootstate=orange`, `flash.locked=0`, `vbmeta.device_state=unlocked`.
- **Stock firmware (AP file) downloaded and extracted**: build
  A125FXXS6CXJ1 from samfw.com (full firmware tar is intact; verified by
  listing/reading its internal tar structure, not by its embedded
  self-checksum trailer, whose exact format we didn't fully reverse — not a
  concern, the tar itself reads cleanly end to end). Caution: samfw.com's
  download flow is laced with fake "Download"/"Install" buttons pushing a
  browser-extension ad/scam ("Browse Aware") — the real link is the
  in-table "Download" → "Download on Browser" option, nothing else on that
  page.
- **boot.img extracted and parsed** (Android boot header v2, 32 MiB,
  kernel 16.2 MB gzip, ramdisk 1.47 MB, embedded DTB 112 KB). Kernel
  cmdline: `bootopt=64S3,32N2,64N2 loop.max_part=7`.
- **Devicetree extracted and dumped to text** (`dump/firmware/fdt_0.txt`,
  via a small custom FDT parser, `dump/firmware/fdt_dump.py` — no `dtc`
  dependency needed). Confirmed from the real DT, not guesswork:
  - Root: `model = "MT6765"`, `compatible = "mediatek,MT6765"`
  - 8x `arm,cortex-a53` CPUs (matches Helio P35: no big.LITTLE
    heterogeneity, just two A53 clusters at different clock caps)
  - PMIC: **MT6357**, via `pwrap@1000d000/main_pmic`, with named regulators
    `buck_vcore`, `buck_vproc`, `buck_vmodem`, `buck_vpa`, `buck_vs1`, and
    many `ldo_*` rails — this is the actual regulator map we'll need for a
    mainline devicetree
  - Display: `mediatek,dsi0` at `0x14014000`
  - GPU: confirms PowerVR Rogue (`interrupt-names = "RGX"`), MFG power
    domain at `0x13000000`, DVFS via `mediatek,mt6765-gpufreq` — consistent
    with "no mainline Mesa driver" conclusion from community research
  - Storage: eMMC via `mediatek,msdc` (4 controller instances)
  - WiFi/BT/combo: `mediatek,mt6765-consys` — MediaTek's own vendor
    connectivity stack (matches `lsmod` on the live device:
    `wlan_drv_gen4m`, `wmt_drv`, `bt_drv_connac1x`, `gps_drv`,
    `fmradio_drv_mt6631`). Likely to be one of the harder parts to mainline
    later; no action needed yet.
  - Did not find a `panel`/`lcm` compatible string in the top-level search —
    panel handling may be elsewhere in the tree or probed differently; not
    yet investigated in detail.
- Files kept locally (never committed — see `.gitignore`):
  `dump/firmware/AP_...tar.md5` (full stock AP, ~4.4 GB), `boot.img`,
  `fdt_0.dtb` / `fdt_0.txt` (extracted devicetree, binary + readable dump).
- Root access: **not available** (adb shell is unprivileged; bootloader
  unlock alone doesn't grant root). `dmesg` and live
  `/sys/firmware/devicetree/base` reads both fail with permission denied
  as a result. Not a blocker — got the devicetree from the firmware image
  instead, which is actually the more correct source for porting work
  anyway (matches what ships, not a live/patched runtime state).

## Bottom line

Not a "weekend port," not "years from zero" either. Real upstream progress
exists for the SoC family; nothing device-specific exists yet for this exact
phone. The open question that decides everything else is GPU: see below.

## What Cheip OS requires (from docs/PORTING.md)

- Unlockable bootloader
- A mainline kernel (or close enough)
- 1 GB+ RAM (A125F has 3-4 GB depending on market — fine)
- Historically phrased as needing "DRM/KMS and a Mesa GPU driver," but the
  shell actually ships a software-rendering fallback
  (`slint/renderer-software` in `shell/Cargo.toml`), and at least one shipped
  device (`motorola-backflip`) runs with `gpu` and `gpu-ui` both listed as
  **missing** — fixed-function/no 3D accel at all. So full GPU accel is
  "nice to have," not an absolute blocker.

## SoC: MediaTek MT6765 (Helio P35)

- Pinctrl driver: merged upstream.
- Clock driver: in mainline, simplified via `mtk_clk_simple_probe` as of
  Linux 6.1.
- Display path (SMI local arbiter / DRM-KMS framebuffer): reported working
  on this SoC family upstream.
- GPU (PowerVR GE8320): **no Mesa/DRM driver exists anywhere in the
  community.** Every "3D accelerated Linux desktop on MT6765" project found
  (Xiaomi Redmi 9A/blossom, TCL 30 SE) uses **libhybris** — a shim that
  wraps Android's closed PowerVR blob for EGL/GLES — not Mesa. Cheip OS's
  own doc line ("downstream kernel can't run the shell, needs Mesa") reads
  as a rule-of-thumb against libhybris/Halium-style ports, which is exactly
  what all current MT6765 GPU accel work actually is.
  → **Working assumption: ship this port with the software renderer and no
  GPU acceleration**, at least initially. Revisit only if someone gets a
  real Mesa driver for PowerVR Rogue-series parts, which does not exist
  today.
- Audio, video decode, thermal: reported broken/unimplemented upstream as
  of the last check.

## Closest prior art (none is this exact phone)

- **`evilMyQueen/linux-mt6765`** (branch `mt6765-devel`, based on Linux 7.1
  mainline) — the real, active mainline bring-up fork for this SoC, by
  evilMyQueen and Arseniy Velikanov (adomerle). Has working SMP, GPIO, SCP,
  Watchdog, PWRAP, ADC, UART, PWM, I2C, SPI, USB, MMC, and DSI (display) for
  MT6765, with device trees for the Nokia 3.1 Plus and partial Redmi 9A
  support. **This is our kernel base.**
  Correction: two other repo names floated earlier in this research
  (`TheKnightSky/linux-mt6765`, `EvilSoCute/linux-mt6765`) turned out to be
  search-summary hallucinations — neither account/repo exists on GitHub.
  Always verify a repo via the GitHub API directly before relying on it.
- **No devicetree exists yet for ANY Samsung A0-series phone**, in this fork
  or anywhere else, mainline or downstream. We would be first.
- **Confirmed via the postmarketOS pmaports GitLab API directly** (not
  guesswork): no `device-samsung-a12`/`a125f` entry exists in `main`,
  `testing` (300+ entries checked), `community` (105 entries checked), or
  `archived` (300+ entries checked). A Lemmy thread (unanswered) shows
  someone else tried `pmbootstrap` against a `samsung-a12` codename
  directly and hit "Could not find aport for package" — consistent with
  this: no real aport exists, whatever they used was local/unofficial.
- **`GaelSchenone/halium-a045m`** — a very detailed, currently-stuck Halium
  (downstream 4.19 vendor kernel + libhybris) port for the Samsung Galaxy
  A04 (SM-A045M, also MT6765, same OEM/board family). Read in full: Phase 1
  (custom kernel boots) and a lot of Phase 2 (Halium system.img builds,
  boot/super repacked and flashed) are done, but the device now hangs
  reproducibly ~20-40 seconds into every boot with what looks like a
  kernel-level core wedge (CPU stops being scheduled entirely — ruled out
  MCDI deep-idle as the cause via a surgical patch; thermal/cpufreq/IRQ
  storm still open suspects). Not directly our problem (different board,
  different approach — true mainline vs. Halium), but it's a live signal
  that Samsung's A0-series MT6765 boards may have a shared early-boot
  landmine worth watching for, and it's a good source for Samsung-specific
  board bring-up gotchas (toolchain quirks, ramdisk/cpio root-ownership
  bugs, sparse-image repacking) even though its kernel approach doesn't fit
  Cheip OS's mainline-only requirement.
- `School-User/TCL30SE-Linux`, `xiaomi-redmi-9a-linux/kernel_xiaomi_blossom_linux`
  — real desktop-Linux-on-MT6765 efforts, libhybris GPU path, useful as
  general MT6765 bring-up reference (clocks, pinctrl, storage).
- `nestuser01/tcl405-mt6765-notes` — notes repo specifically about *mainline*
  (non-Halium) attempts on this chip; worth reading before writing any
  devicetree.
- No MediaTek support in `lk2nd` at all (Qualcomm-only project). Cheip OS's
  usual boot-chain approach (lk2nd/lk1st chainload) does **not** apply here.
  The boot flow needs to be the standard Android MediaTek route instead:
  build a postmarketOS boot image and get it onto the device via Samsung's
  Download Mode (Odin-style), not fastboot. SM-A125F has existing TWRP
  support per XDA, which at minimum confirms custom-image flashing is
  possible on this unit through the normal Android recovery/Download Mode
  path.

## What the one working reference board (Nokia 3.1 Plus, "roo") actually shows

Cloned `evilMyQueen/linux-mt6765` locally (`dump/kernel-mt6765/`, not
committed) and read `mt6765-nokia-roo.dts` directly. Important, sobering,
concrete findings — this is the *only* board with any real-hardware
confirmation in this fork, so its limits matter:

- **MT6357 regulator/PMIC support is real and in active use** — confirmed
  via `mt6357.dtsi` + `&mt6357_pmic`, `mt6357_vproc_reg`, `mt6357_vemc_reg`,
  etc. This directly answers our earlier open question: yes, our PMIC
  (found in the vendor DT pulled from the phone) has working mainline
  support already. Good news, and a big part of why this fork is a
  reasonable base at all.
- **Only 4 of 8 CPU cores work.** `cpu4`-`cpu7` (the second
  Cortex-A53 cluster) are hard-disabled with the comment "Fail to power up
  MP1 cluster due to Firmware bug (ALPS10)". So even the best-case
  reference board runs on half the CPU cores. Worth setting expectations
  accordingly — may or may not affect our specific board the same way.
- **Display is NOT working on the reference board either.** The entire
  `&dsi_phy` / `&dsi` / panel block is commented out in the board DTS. So
  "display path reported working upstream" (from earlier community
  research) means the *SoC-level* DSI controller code exists in
  `mt6765.dtsi`, not that any board has a confirmed working panel yet.
  Getting our own panel working is genuinely unproven territory, not a
  "just copy the working example" task — this is likely the single
  riskiest part of the whole port.
- Storage (eMMC `mmc0`, SD card `mmc1`), UART console, and USB OTG all have
  complete, real, working pin/regulator wiring in this example — direct,
  reusable templates for those parts.
- The Nokia board uses a *different* secondary PMIC (`mt6370`, Richtek/MTK,
  handles charger/backlight/flashlight) that our Samsung board almost
  certainly doesn't have — that part of the template doesn't transfer, only
  the core `mt6357` usage does.

## Open questions before any real work starts

1. **Bootloader/OEM unlock** on this specific unit — carrier and region
   matter (some Samsung variants disable it). This has to be checked by
   hand on the physical phone: Settings → About phone → tap Build number
   7x → Developer options → look for "OEM unlocking."
2. Exact region/CSC and Android version on the phone (determines which
   vendor kernel source / firmware applies).
3. Whether to target the MT6765 generic mainline tree (TheKnightSky's
   `linux-mt6765` `mt6765-devel` branch, or whatever fork is currently
   active — the `EvilSoCute/linux-mt6765` link found in search is 404 now,
   needs re-checking) as the kernel base, adapting a Samsung-A0xx-family
   devicetree onto it, rather than starting from Samsung's own downstream
   4.19 kernel source.

## Sources checked

- github.com/Kiran7321/cheip-os — docs/PORTING.md, docs/PORT-WITH-CLAUDE.md,
  devices/*/device.json, shell/Cargo.toml, .github/ISSUE_TEMPLATE/device.yml
- lore.kernel.org / lkml.iu.edu MT6765 pinctrl/clk patch threads
- wiki.nura.eco (postmarketOS wiki successor) — blocked by bot protection on
  direct fetch, info came through search snippets only; re-verify directly
  when possible
- lemmy.world/post/190808 (samsung-a12 pmbootstrap issue report)
- GitHub search for `linux-mt6765`, `android_kernel_samsung_a12`
