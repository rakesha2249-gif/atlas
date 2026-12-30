# SM-A217F Chrome GPU-channel timeout investigation

Status: diagnostic-only. No verified Chrome fix or Mali runtime-behavior patch has been produced.

## Confirmed evidence

- Device target: Samsung SM-A217F (Galaxy A21s).
- Reported symptom: Chrome Stable starts and the phone reboots; Firefox reportedly works.
- Chrome tombstone abort: `Timed out waiting for GPU channel` in `content/browser/gpu/browser_gpu_channel_host_factory.cc`.
- This is a userspace Chrome SIGTRAP. It does not, by itself, prove a kernel panic or identify a Mali driver fault.
- The V13 workflow imports a Mali Bifrost R49P1 donor driver from a Linux 5.10 Exynos850 tree into a Linux 4.19.325 tree. This is an experimental cross-version integration, not proof of Android vendor ABI compatibility.
- The build workflow run `52764025988` completed successfully on branch `a21s-ui9-v13-gpu-fix`, commit `8191994f96a8f43ab2d8a35b17416bff17e64c10`.
- The successful job steps include donor GPU checkout, R49P1 import, V13 config, and raw Image upload. The job does not show a Chrome-specific source fix or a device test.
- The workflow artifacts are named `A21s-V12-BakaSU-raw-kernel-UNTESTED` and `A21s-V12-BakaSU-full-build-report`. The output is a raw ARM64 `Image`, not a flashable `boot.img`.
- Existing config selections in the V13 config include `CONFIG_MALI_BIFROST_R49P1=y`, `CONFIG_SOC_EXYNOS3830_ANDROID_VERSION_V=y`, `CONFIG_MALI_MIDGARD=y`, and `CONFIG_TRACE_GPU_POWER=y`.

## Safe diagnostic sequence

1. Preserve the known-booting V12 image and recovery/boot backup. Do not flash a raw kernel `Image` as if it were a `boot.img`.
2. Capture logs immediately before and during one Chrome launch:
   ```sh
   adb logcat -c
   adb shell su -c 'dmesg -w'
   # In another terminal:
   adb logcat -b all -v threadtime
   ```
   Save both streams until the reboot. If the device reboots too quickly, collect persistent pstore/ramoops records after reboot:
   ```sh
   adb shell su -c 'ls -l /sys/fs/pstore; for f in /sys/fs/pstore/*; do echo "===== $f ====="; cat "$f"; done'
   ```
3. Record GPU-related properties and available debugfs/devfreq nodes before Chrome launch:
   ```sh
   adb shell getprop | grep -iE 'gpu|mali|gralloc'
   adb shell su -c 'mount -t debugfs none /sys/kernel/debug 2>/dev/null; find /sys/kernel/debug /sys/class/devfreq -maxdepth 3 -iname "*mali*" -o -iname "*gpu*" 2>/dev/null'
   ```
   Only read nodes that actually exist on this kernel.
4. Compare Chrome with GPU acceleration disabled using Chrome's supported settings/flags for the installed build. If the reboot stops, that supports (but does not prove) a GPU-path hypothesis.
5. Select a narrow driver patch only after kernel-side evidence identifies a Mali fault, IRQ timeout, MMU fault, watchdog, or panic.

## Build and flashing constraints

- A successful compile is not a device validation.
- No Chrome-specific fix has been verified.
- Do not flash the raw Image directly or advertise it as a Chrome fix.
- Do not replace the known-booting kernel without a verified device-specific boot image, backup, and recovery path.
