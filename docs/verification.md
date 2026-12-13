# Verification and recorded results

The organization change did not run hardware tests or suspend this machine.

| Check | Earlier evidence | Still needed |
| --- | --- | --- |
| Original audio | Speaker and microphone acoustic tests passed on October 13 | Repeat with current patched driver |
| Audio resume | Patched module built for both kernels and loaded November 8; PipeWire devices present | Acoustic checks before and after several sleep cycles |
| Keyboard backlight | Manual pre/post restored 255 → 0 → 255 | Confirm lid-close blanking and wake restoration |
| Thunderbolt suspend | Local package installed November 7; user later confirmed sleep/wake | Repeated peripheral checks and sleep battery measurement |

For a deliberate hardware check:

1. Check `dkms status`, `cat /sys/power/mem_sleep` (expect `[s2idle] deep`),
   and `lsmod | rg tb_ar_shim`.
2. Attach Yeti X and Sound Blaster Play! 3 and run `bash audio/test-audio.sh`.
   This plays a tone, changes internal speaker volume to 40% and USB playback
   volume to 60%, and unmutes internal playback. Record/restore your preferred
   levels afterward. PASS requires the tone component to exceed 20 times the
   baseline floor. Original recorded tone amplitudes were about 390–500 for speakers and
   640–1080 for the microphone, versus near-zero silent baselines.
3. Perform several lid-close/wake cycles, checking speakers, microphone,
   backlight restoration, Wi-Fi, and USB-C devices after each cycle.
4. Inspect `journalctl -b -k` for Thunderbolt and PM errors, and measure battery
   drain before relying on extended sleep.

Record new results with date, kernel versions, patch/module versions, and the
specific tests performed. Keep historical results distinct from fresh checks.

## Unified setup software validation

The installer adds read-only `status`, `plan`, and `verify` commands. Its
[validation record and future-session handoff](setup-handoff.md) documents
package builds, real DKMS installation and rollback in an isolated Arch root,
and remaining Omarchy/Limine and hardware acceptance. These software checks did
not reboot, suspend, or acoustically retest the working Mac. The historical
hardware results above are unchanged.

## Kernel 7.3.6 build fix, December 13, 2026

Omarchy 4.6.1, kernels `7.3.6-17-omarchy` and `7.3.6-arch1-2`, driver
`0.1.resume1` with the resume and jack-table patches:

- DKMS build and install succeeded for both kernels. The module was reloaded
  without a reboot on `7.3.6-17-omarchy`.
- A 3 s, 1 kHz tone played on the internal speakers and recorded on the internal
  microphone measured 39429 against a silent baseline of 329 (peak 100 ms
  window, raw 16-bit amplitude). This is a combined speaker/mic check, not the
  separate USB-device test in `audio/test-audio.sh`.
- `a1708-setup build` succeeded and the 29 automated tests passed. The new
  `0.1.resume1-2` package was not installed on this machine.
- Not tested: booting the arch kernel, headphones, reboot, or sleep/wake.
