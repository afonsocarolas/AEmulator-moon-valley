# AEmulator Moon Valley modification notice

**AEmulator Moon Valley** is a modified fork of
[somerandomusernam2/AEmulator-Plus](https://github.com/somerandomusernam2/AEmulator-Plus)
(version `0.0.0.3.12`). It remains licensed under the GNU General Public License, version 3; see [LICENSE](LICENSE).

Modifications for Moon Valley are dated from 2026-11-14: the app name and package id
(`app.aemu.moonvalley`), a moonlit colour palette, a starry-sky home screen with a moon-phase button, and the
Moon Valley easter egg (`app/src/main/java/app/aemu/ui/MoonValley.kt`). Files modified for Moon Valley carry a
dated "Moon Valley" / "Modified for AEmulator Moon Valley" notice. All AEmulator Plus, Sunset and AEmulator notices
below are retained unchanged.

2026-11-21: VR mode on Meta Quest (`app/src/main/cpp/vr.cpp`, `core/VrNative.kt`, `ui/VrActivity.kt`). It links the
Khronos OpenXR loader (`org.khronos.openxr:openxr_loader_for_android`, Apache License 2.0, shipped as
`libopenxr_loader.so`), which is licensed independently of this app.

2026-11-22: Sony's packed precompiled code ("codx", LZMA inside a stub ELF; Xperia C3 and other Sony Lollipop firmware)
is unpacked before the first start (`core/SonyCodx.kt`, called from `TreeFixer.protectOat`).

2026-11-23: two-screen phones (ZTE Axon M, 7.1.2): both panels as one 2160x1920 screen, a hinge sensor
(`native/sensorshal`, shipped as `engines/common/sensors.aemu_hall64.so`), the modes in the menu (`core/DualScreen.kt`,
`ui/DualScreenUi.kt`).

2026-11-23: the first Galaxy Tab (GT-P1000 and its versions, 2.2 / 2.3): a 600x1024 screen after import
(`importer/Analyzer.kt`); the CSC inside `cache.rfs` and the Samsung keyboard's data (/system/T9DB) are imported
(`importer/CscPackage.kt`, `core/CscImport.kt`, `importer/Importer.kt`); /dbdata/db-journal, where its SQLite
keeps the journals, is created at every start (`core/TreeFixer.kt`); the quarter turn in its touch code is removed
(`core/SidewaysTouchPatch.kt`).

2026-11-24: with the GPU on, a guest that draws into the framebuffer (Android 1.0-1.5) is shown instead of the empty GPU
surface (`core/ScreenSide.kt`, `core/GuestVm.kt`, `ui/VmActivity.kt`). Firmware that switches GPU composition off in
build.prop (Samsung Galaxy 5) gets it switched on while the GPU is on (`core/SoftwareComposition.kt`, `core/GuestVm.kt`),
and its own 240x320 screen after import (`importer/Analyzer.kt`).

2026-11-25: Android 2.3: SurfaceFlinger's screen-off animation is skipped, nothing would turn the screen on again after it
(Xperia Play: black from the start) (`core/ScreenOffAnimationPatch.kt`, `core/TreeFixer.kt`, `core/ElfPatch.kt`). The
emulated modem speaks the RIL of Sony Ericsson's 2.3 (`core/SemcRil.kt`, `core/Stubs.kt`); the programs that watch its
slide-out keypad are not started (`core/InitPlan.kt`), and its system process may open the touch screen twice
(`core/GuestVm.kt`, `core/InputService.kt`).

2026-11-25: the Xperia Play's slide-out gamepad, on the screen or with a real controller: the guest shim answers for the
phone's two keypads and its slider (`native/guestshim/vinput.h`, libaemushim.so rebuilt; `core/XperiaPad.kt`,
`core/InputService.kt`, `core/GuestVm.kt`, `ui/GamepadOverlay.kt`, `ui/VmActivity.kt`, `res/values/strings_moon.xml`). Its
D-pad is not turned with the screen.

2026-11-25: the S Pen of Samsung's Galaxy Notes, with a real stylus or a finger: touch with pressure, hovering, the pen's
button and the switch of its slot. The guest shim answers for Samsung's digitizer "sec_e-pen" (`native/guestshim/vinput.h`,
libaemushim.so rebuilt); on the arm64 engine the touch screen reports the pen (`core/SPen.kt`, `core/InputService.kt`,
`core/GuestVm.kt`, `ui/SPenBar.kt`, `ui/GuestScreen.kt`, `ui/VmActivity.kt`, `res/values/strings_moon.xml`).

2026-11-26: the Xperia Play's two touchpads, on the screen with the gamepad or with a controller's right stick: the guest
shim answers for Sony's "synaptics_touchpad" (`native/guestshim/vinput.h`, libaemushim.so rebuilt; `core/XperiaPad.kt`,
`core/InputService.kt`, `ui/GamepadOverlay.kt`, `ui/VmActivity.kt`).

2026-11-26: "Copy app data…" in the machine's menu puts a game's data folder into /data/data/<package> and gives its files
to the app (`core/AppDataImport.kt`, `ui/VmActivity.kt`, `res/values/strings_moon.xml`).

2026-11-26: Android 2.3 firmware that keeps its own default gralloc gets a small wrapper in front of it that allocates
video (YUV) buffers too; FIFA 10 on the Xperia Play stayed black waiting for its intro movie
(`native/grallocwrap/gralloc_gb.c`, `build-gb.sh`, asset `engines/kk/gralloc.yuv-gb.so`; `core/TreeFixer.kt`).

2026-11-26: the OUYA's controller, on the screen or with a Bluetooth or USB controller: the guest shim answers for an
"OUYA Game Controller" with the OUYA's ids, whose buttons are read from the firmware's own key layout
(`native/guestshim/vinput.h`, libaemushim.so rebuilt; `core/OuyaPad.kt`, `core/InputService.kt`, `core/GuestVm.kt`,
`ui/OuyaOverlay.kt`, `ui/VmActivity.kt`, `res/values/strings_moon.xml`). The OUYA's first-time setup, which needs
OUYA's closed servers, is marked done in the launcher's preferences (`core/TreeFixer.kt`).

2026-11-27: the on-screen controllers can be arranged (Edit controls: move and size each control, opacity), kept per
machine (`core/PadLayout.kt`, `ui/PadEdit.kt`, `ui/GamepadOverlay.kt`, `ui/OuyaOverlay.kt`, `ui/VmActivity.kt`,
`res/values/strings_moon.xml`).

2026-11-27: apps that install to the SD card (Android 2.2 and later, e.g. Minecraft - Pocket Edition) get real secure
containers from the vold stand-in (`core/AsecStore.kt`, `core/Stubs.kt`, `core/GuestVm.kt`). eglChooseConfig in the
32-bit GL shim hands on no more configs than it was given room for, all of them ones eglGetConfigs lists (native games
on 2.3 had a black screen: `native/glsplit/split.c`, `native/glsplit/gen.py`, `assets/engines/kk/libGLES_split.so`).

2026-11-28: Turn picture turns the machine's screen a quarter at a time, kept per machine, with touch and the gamepad
turning with it (`ui/VmActivity.kt`, `res/values/strings_moon.xml`).

---

# AEmulator Plus modification notice

**AEmulator Plus** is a modified fork of
[drel4/AEmulator-Sunset](https://github.com/drel4/AEmulator-Sunset), which is a modified fork of [uxazu/AEmulator](https://github.com/uxazu/AEmulator). It remains licensed
under the GNU General Public License, version 3; see [LICENSE](LICENSE).

The upstream project grew from the HTC Desire HD and HTC One M7 emulators by
the [original engine author](https://t.me/istratiit_ech). Those credits and the
upstream Git history are intentionally preserved.

**Modification statement:** AEmulator Plus was derived from AEmulator Sunset
`0.0.0.3-sunset.30`. Modifications by somerandomusernam2 (GitHub display name
somerandomusername2) are dated from 2026-10-04; the individual changes are recorded in this
repository's Git history. Files modified for Plus carry a dated
"Modified for AEmulator Plus" notice.

This work has been
modified by somerandomusernam2 and contributors to AEmulator Sunset. Original copyright,
license notices, credits and Git history are retained; no upstream authorship
is claimed for Plus's additions.

Source code for AEmulator Plus releases, including the exact tagged revision
used to build each APK, is published at:

<https://github.com/somerandomusernam2/AEmulator-Plus>

The Plus and Sunset application and fork-owned modifications are released under GPL-3.0.
This does not relicense independently licensed dependencies or user firmware.
See [build/source instructions](docs/build-source.md) and the
[source/licensing audit](docs/license-audit.md).

## Dated modifications

- **2026-10-04**: fork of Sunset `0.0.0.3-sunset.30`; Plus application changes
  (settings, importers, UI, helper bridges) from this date onward.
- **2026-10-11**: host microphone input. Added the host-side bridge
  (`app/src/main/java/app/aemu/core/MicBridge.kt`, `MicProtocol.kt`), the
  guest-side channel in `native/audiohal/audio_hal.c` and rebuilt the six
  `app/src/main/assets/engines/kk/audio.primary.*.so` libraries from that
  source with `native/audiohal/build-zig.sh` (LLVM/`zig cc`, no NDK). These six
  binaries are now reproducible from source tracked in this repository;
  `audio.primary.default.so` (the inherited HTC-layout HAL for Sense ROMs) is
  unchanged and still has no source mapping here.
- **2026-10-12**: merged from the AEmulator Super Plus fork (itself forked from Plus `0.0.0.2.9`;
  GPL-3.0), by manual diff against the fork point. Only these
  features were taken: European Portuguese (`pt-PT`: `app/l10n/langs/pt-PT.py`,
  `app/src/main/res/values-pt-rPT/strings.xml`, language list and `locales_config.xml`); Wi-Fi signal
  strength and nearby (locked) networks (`WifiEmu.kt`, `app/guest-wifi/**` and the rebuilt
  `aemu-wifi.jar`); configurable fake SIM cards (`SimCard.kt`, `SimSettings.kt`, `LegacySimIo.kt`, the
  SIM handling in `RilStub` in `Stubs.kt`, and the matching `VmSettings` fields and settings UI).
  Not taken: the 3D firmware library and the Android 8.x / Treble work.
- **2026-10-12** (second merge from the same fork): the VM screen theme editor. Added
  `app/src/main/java/app/aemu/core/VmTheme.kt` and `app/src/main/java/app/aemu/ui/ThemeSettings.kt`; the glyph
  sets, colours and press feedback in `HoloNavigation.kt`; the theme hooks in `VmActivity.kt`
  (bar, frame picture, rounded screen corners) and `AppSettingsActivity.kt` (the theme row replaces the navbar
  style switch); the `holoNavbar` flag in `AppPrefs.kt`; the `th_*` and `as_navbar_holo` strings
  (en, pt-BR, pt-PT). Not taken: the 3D firmware library and the other Super Plus changes.

- **2026-10-14**: raw NAND partition dumps (`mtd0.img`, `mtd1.img`, ... as found in HTC Sooner firmware). Added
  `app/src/main/java/app/aemu/importer/NandDump.kt`; `Importer.kt` (`importMtdDump`, hooks in `handle()` and the 7z
  loop); `Yaffs2Reader.kt` (the 2048+64 "sector row" spare layout); `BootImage.kt` (kernel with an appended gzip
  ramdisk, no `ANDROID!` header).

- **2026-10-23**: Android-x86 ISO images (live CD / installer `.iso`, also Bliss OS, PrimeOS ...). Added
  `app/src/main/java/app/aemu/importer/Iso9660.kt` (read-only ISO 9660 / Rock Ridge reader) and
  `app/src/test/java/app/aemu/importer/Iso9660Test.kt`; `Importer.kt` (`importIso`, the ISO probe in `handle()`); the
  `imp_iso_no_system` string; `docs/import-format-support.md`, `docs/x86-guest.md` and the README feature list.

**Unresolved source-provenance gap:** this checkout contains inherited prebuilt
engine binaries for which matching source, patches and build instructions have
not been located or verified. The tagged checkout can rebuild the APK using
those prebuilts, but is not established as complete Corresponding Source for
every bundled component. This notice is not a claim of full GPL compliance;
publishing notices or hashes does not remedy missing required source.

- **2026-10-24**: raw Spreadtrum/Unisoc partition dumps whose images are numbered in partition-table order
  (`26.system.img`, `28.vendor.img`, `25.boot.img` ...): `PartitionNames.kt` ignores the numeric prefix (the vendor
  partition was never read, so the guest lacked the firmware's own /vendor HAL services and passthrough impls) and
  `PartitionNamesTest.kt` covers it; `TreeFixer.kt` keeps a 32-bit firmware's own allocator/keymaster service instead
  of the engine's stand-in host. Binary patches of the inherited 32-bit engine hosts (no source in this tree): the
  mangled name `configureRpcThreadpool` had length prefix 20 instead of 22 (allocator host for kernels 26/27, audio and
  sensors hosts for kernel 34), and the kernel-27 plain audio host now loads `android.hardware.audio@2.0-impl.so`
  instead of the MediaTek-only `-impl-mediatek` name. Not boot-tested.
- **2026-10-24 (2)**: the engine's 32-bit allocator host also had a wrong hand-written mangled name for
  `std::string` (missing one `E` after `char_traitsIc`; fixed in `native/allocsvc/allocator_service.cpp`, the shipped
  binary cannot be patched in place). On a 32-bit firmware `TreeFixer.kt` now puts the firmware's own allocator /
  keymaster service back when an earlier start replaced it with the engine's host.
- **2026-10-24 (3)**: the one-time restart of the system after the first boot (past the setup wizard) now happens only
  when "Skip setup wizard" is switched on, and that setting is offered for every release from API 16 up (it was
  hidden above API 25).
- **2026-10-28**: the Google TV Streamer Pro (`kirkwoodpro`) boot patch of 2026-10-25 is removed (`LockSettingsBlobPatch.kt`, its
  test and `TreeFixer.lockSettingsBlobGuard()`; the dex reading helpers the Watchdog patch shares with it moved to
  `DexTools.kt`). It hid the symptom (`SyntheticPasswordCrypto.createBlob` failing in `KeyStore.setEntry`, then zygote exit 137)
  and not the cause: the 32-bit software keymaster HAL crashes inside `importKey` (exit 139) when its libraries are of two
  releases, because `libkeymaster_portable` calls virtual methods of objects `libsoftkeymasterdevice` builds and the vtable
  slots differ (the backtrace ends in `PureSoftKeymasterContext::~PureSoftKeymasterContext()` called from
  `SymmetricKeyFactory::ImportKey`). `KeymasterLibs.kt` brought missing libraries over one by one, so a firmware that has part of
  the family in `/vendor/lib` ended up with a mixture; it now makes the whole family the platform's copy (the firmware's files
  are kept in `system/.aemu-parked`) and logs where each member comes from. `TreeFixer.systemWatchdogGuard()` puts back the stock
  `services.jar` when the one in the tree was patched by the removed code.
- **2026-10-30**: recovery embedded in the kernel (early Samsung style, Galaxy S GT-I9000 and its generation). The kernel's
  built-in initramfs holds Android's `init.rc` and the 3e recovery (`/sbin/recovery`, `/res`, `/recovery.rc`) in one cpio, and
  `/init` picks one by the `bootmode=` command-line argument; there is no recovery partition in the Odin package. When the
  firmware brings no recovery image, `Importer.kt` now installs the boot ramdisk as the recovery too
  (`RecoveryImage.isEmbedded` / `installEmbedded`; a ramdisk with `/sbin/recovery` and no zygote is still a plain recovery
  image). `RecoveryImage` also reads `/res/recovery.fstab` and accepts `rfs` volumes. Tested by `RecoveryEmbeddedTest.kt`.
  Not boot-tested in the app.
- **2026-10-30 (2)**: a recovery that exits with code 159 (SIGSYS, killed by Android's app sandbox in a system call it does
  not allow) switches `run/recovery.strace` on, so the next try writes `run/recovery.trace`, and its tail goes into
  `run/recovery-last.log` (`GuestVm.kt`).
- **2026-11-07**: two boot failures fixed (not boot-tested on a phone).
  1. Android 12L (API 32) runs on kernel 31, whose runner (`native/guest64/31/run64.c`) did not translate `SO_PEERCRED`
     (kernels 33+ do). The 32-bit zygote therefore saw system_server as the app's uid and died with "Only system UID is allowed
     to connect to Zygote" (`zygote_secondary exited (code 0)`). The translation block of kernel 33 is now in kernel 31;
     `libaemu64_31.so` is rebuilt from it.
  2. Android 14 (kernel 34): the engine's audio service registered HAL 4.0 only, and 14's AudioFlinger found no usable
     version ("Found no HAL version", null deref in `AudioFlinger::onFirstRef`, audioserver exit 139, black screen). The
     engine's 4.0 implementation libraries are removed from `n64-34-own`, so the service registers 2.0 (its fallback), and the
     manifests of `n64-34-own` / `n64-34-gsi` declare audio and audio.effect 2.0.
- **2026-11-09**: several machines at once, in one window with tabs (written without a build or a phone: not compiled, not
  tested). Each machine runs in a process slot of its own (`:vm`, `:vm1`..`:vm3`, with `:binderN` / `:glN` helpers for the
  GB engine): `core/VmSlots.kt` (slot bookkeeping), `core/TabRegistry.kt` (the open tabs, shared between processes),
  `core/KeeperSlots.kt`, `ui/VmActivitySlots.kt`, `dev/lk/dhd/BinderSlot{1,2,3}.java`, `GlSlot{1,2,3}.java`, and the
  matching manifest entries. `Keeper.kt`, `LiveVmStatus.kt`, `VmStorageLease.kt` (one lock per slot; reset/import/export take
  all of them) and `GuestVm.kt` (`killLeftovers` now only ends the processes of its own machine) were made per slot. The
  library and every machine window share one task and one tab bar (`ui/TabBar.kt`): a small library tab, then one tab per
  open machine named with its first 10 characters and "..."; closing a tab asks whether to minimize (the tab goes, the
  machine keeps running) or shut down. `VmActivity.kt`, `MainActivity.kt`, `Home.kt`, `Library3D.kt`, `LibraryModel.kt` adapted;
  the VNC server takes the first free port from 5900.
- **2026-11-09**: two machines on one tab (split screen), on top of the multi-instance tabs (written without a build or a
  phone: not compiled, not tested). Pressing, holding and dragging a tab onto the machine's screen shows a preview of the half
  it will take (top, bottom, left or right, like snapping a window); dropping it there makes one tab of two machines, titled
  "2 tabs". Each machine keeps a window of its own (its own tab bar, navigation bar and menu button) and the two windows
  share the screen: the base window is made half of the screen, the other machine's window is a translucent overlay
  activity (`VmOverlayActivity*`, `Theme.AEmulator.Vm.Overlay`) on its other half, so the base window stays visible and
  running beneath it. `core/TabRegistry.kt` stores tabs of two machines (`base+overlay@side`) and re-fits every window when
  the list changes; `core/SplitLayout.kt` (geometry), `ui/SplitDrop.kt` (drag shadow and drop zones), `ui/TabBar.kt`,
  `ui/VmActivity.kt` and `AndroidManifest.xml` adapted. Closing a tab of two asks: separate, minimize both or shut down both.
- **2026-11-10**: fix for the split-screen tabs (not compiled, not tested): the tab bar's dialogs are a transparent window of
  their own over the whole screen (`ui/TabDialogActivity.kt`, `Theme.AEmulator.TabDialog`) instead of a dialog of one half,
  which the other half covered. The close button of a tab of two machines now asks to split it back into two tabs (nothing is
  closed), and the dialog goes away by itself when its tab changes.

2026-12-10: Moon Valley's journey, behind the full-moon easter egg (`ui/MoonValley.kt`, `res/values/strings_moon.xml`). Breathe with the moon: the moon grows and shrinks to guide slow breathing (same files).
