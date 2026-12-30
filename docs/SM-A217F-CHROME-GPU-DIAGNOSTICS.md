# SM-A217F Chrome GPU-channel timeout investigation

Status: diagnostic-only; no Mali register, IRQ, MMU, DVFS, or memory-management behavior is changed by this document.

## Confirmed evidence

- Device target: Samsung SM-A217F (Galaxy A21s).
- Reported symptom: Chrome Stable starts and then the phone reboots; Firefox reportedly works.
- Chrome tombstone abort: `Timed out waiting for GPU channel` in `content/browser/gpu/browser_gpu_channel_host_factory.cc`.
- The tombstone is a userspace Chrome SIGTRAP. By itself it does not prove a kernel panic or identify a Mali driver fault.
- The V12 workflow imports a Mali Bifrost R49P1 donor driver from a Linux 5.10 Exynos850 tree into a Linux 4.19.325 tree. This is an experimental cross-version integration, not proof of Android vendor ABI compatibility.
- Existing config selections include `CONFIG_MALI_BIFROST_R49P1=y`, `CONFIG_SOC_EXYNOS3830_ANDROID_VERSION_V=y`, and `CONFIG_MALI_MIDGARD=y`.

## Safe diagnostic sequence

1. Preserve the known-booting V12 image and recovery/boot backup. Do not flash a raw kernel `Image` as if it were a boot.img.
2. Capture a complete log immediately before and during one Chrome launch:
   ```sh
   adb logcat -c
   adb shell dmesg -w
   # In another terminal:
   adb logcat -b all -v threadtime
   ```
   Save both streams until the reboot. If the device reboots too quickly, collect the persistent pstore/ramoops records after reboot:
   ```sh
   adb shell su -c 'ls -l /sys/fs/pstore; cat /sys/fs/pstore/console-ramoops*'
   ```
3. Record GPU driver identity and runtime state before launching Chrome:
   ```sh
   adb shell getprop | grep -iE 'gpu|mali|gralloc'
   adb shell su -c 'cat /sys/kernel/debug/gpu/ dvfs 2>/dev/null'
   adb shell ls /sys/class/devfreq/
   ```
   (Use the actual paths exposed by this kernel; debugfs may need to be mounted.)
4. Run a reversible software-rendering / GPU-disabled Chrome comparison on the same ROM. If that avoids the reboot, it strengthens the GPU path hypothesis but does not alone identify the faulty kernel function.
5. Only after obtaining kernel-side evidence (Mali fault, IRQ timeout, MMU fault, watchdog, or panic trace) should a narrowly scoped driver patch be selected.

## Build and flashing constraints

- The current workflow produces a raw ARM64 kernel `Image`, not a complete boot image.
- A successful compile is not a device validation.
- Do not advertise any artifact as a Chrome fix until it boots and Chrome is tested on SM-A217F, with a recovery path available.
