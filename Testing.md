# Testing

CI builds `master` against every kernel series from 6.5 to 7.4 and runs the fuzzers, but it can't plug in a dongle. This page says what ran on real hardware, and what still has to.

Test setup: one `045e:02e6` dongle, Elite Series 1 and Series pads, Bazzite. Note the commit you tested (`git log -1 --oneline`) with each result.

## Status

| Change | Ran on hardware |
|---|---|
| Warm start: WLAN reset, RX drain, radio stop ([`77301ce`](https://github.com/jeanbottein/xonedo/commit/77301ce), [`6d47707`](https://github.com/jeanbottein/xonedo/commit/6d47707), [`9fbc7d6`](https://github.com/jeanbottein/xonedo/commit/9fbc7d6)) | yes: upload stalls 3 in 13 → 0 in 180+ warm loads; daily use since November |
| Confirmed MCU commands ([`3ea4da7`](https://github.com/jeanbottein/xonedo/commit/3ea4da7)) | yes: daily use since 2026-11-28, warm reloads, `failed 0` |
| Self-reset forgets clients and pairing ([`66be973`](https://github.com/jeanbottein/xonedo/commit/66be973)) | yes: a real self-reset on 2026-11-30, pad back in 4 s, pairing off after 60 s |
| Auth callback under `drv_lock` ([`53bbded`](https://github.com/jeanbottein/xonedo/commit/53bbded)) | yes: 3 connections on 2026-11-30 (not under the debug kernel) |
| OUT buffer error paths ([`7293ba2`](https://github.com/jeanbottein/xonedo/commit/7293ba2)) | yes: battery pull, switch-off and unplug while rumbling, no kernel warning |
| Rumble timer after remove ([`72631e5`](https://github.com/jeanbottein/xonedo/commit/72631e5)) | yes on the host (2026-11-30), not under the debug kernel |
| Auth: sleeping allocation, heap overflow ([`44f2c3c`](https://github.com/jeanbottein/xonedo/commit/44f2c3c), [`367658f`](https://github.com/jeanbottein/xonedo/commit/367658f)) | found under the debug kernel; the fixed build runs daily on the host, not re-run under the debug kernel |
| `disable_rumble` ([`fa57fe0`](https://github.com/jeanbottein/xonedo/commit/fa57fe0), [`cda308a`](https://github.com/jeanbottein/xonedo/commit/cda308a)) | no |
| `make install` downloads the firmware ([`4700289`](https://github.com/jeanbottein/xonedo/commit/4700289)) | no |
| Shutdown hook on 6.6.157+ ([`1cb4b9f`](https://github.com/jeanbottein/xonedo/commit/1cb4b9f)) | no (we run 7.x) |
| `xone_mtnet` (new dongle `02fe`) | never (no `02fe`) |

## A. Quick checks on the host (about 30 minutes, normal kernel)

Install a debug build so the `xone-fix:` lines are logged: `git pull && sudo make install-debug`. Keep a log window open: `journalctl -kf | grep -E 'xone|gip'`. After each check, the MCU stats line (`journalctl -k | grep 'MCU stats' | tail -1`) should show `failed 0`.

1. **Fresh install.** `sudo ./uninstall.sh`, delete `/lib/firmware/xone_dongle_02e6.bin`, then `sudo make install-debug`. **Pass:** the firmware file is back, and the dongle works after a replug.
2. **Cold start.** Unplug the dongle, wait 5 s, plug it back in, switch the pad on. **Pass:** the pad connects within 15 s, and pairing ends about 60 s after the plug (`cat /sys/bus/usb/drivers/xone-dongle/*/pairing` reads `0`).
3. **Warm reloads, 5 times:** `sudo modprobe -r xone_gip_gamepad xone_dongle xone_gip && sudo modprobe xone_dongle`, then switch the pad on. **Pass:** the pad connects every time, with no `-110`, `-121` or `-71` errors.
4. **Three connections.** Switch the pad on and off three times (hold the Xbox button 6 s). **Pass:** no `set encryption key failed`, `compute PRF failed` or `send complete failed`.
5. **Rumble, then switch off.** Rumble the pad (`fftest`, or the helper below) and switch it off mid-rumble; once more pulling the batteries. **Pass:** no kernel warning, the pad reconnects.
6. **Self-reset.** Can't be forced. Look once a day: `journalctl -k -b | grep 'resetting the dongle'`. **Pass:** the pad reconnects by itself, `pairing` reads `0` within 60 s, `active_clients` matches the pads that are on.
7. **`disable_rumble`.** `options xone_gip_gamepad disable_rumble=Y` in `/etc/modprobe.d/`, reload. **Pass:** `Rumble is disabled.` in the log, no force feedback; also with `trigger_rumble_mode=1`.
8. **Unplug with the pad on, while rumbling.** **Pass:** the unplug finishes at once (no `power off failed: -110`), `lsusb` doesn't hang, the pad comes back after a replug.
9. **Reboot with the pad on, 3 times** (dlundqvist/xone#227). **Pass:** no replug needed, the pad reconnects by itself.
10. **Suspend (S3), 3 times.** **Pass:** after resume the pad reconnects without a replug, no `init radio failed`. Known issue: about one resume in three leaves the dongle deaf; a fix is being tested on `experimental`.

Rumble helper: `gcc -O2 -o xone-test-helper tests/hardware/xone-test-helper.c`, then `./xone-test-helper rumble /dev/input/eventN 30000` (changes the effect every 20 ms). `./xone-test-helper reset /dev/bus/usb/BBB/DDD` does a USB reset, which takes the same path as the driver's self-reset.

## B. Debug-kernel run (about 25 minutes, Fedora `kernel-debug` VM)

Catches what the host can't see: KASAN, lockdep, sleeping in atomic context, timer objects used after free. Instructions in [`tests/hardware/README.md`](https://github.com/jeanbottein/xonedo/blob/master/tests/hardware/README.md):

```
sudo tests/hardware/xone-debug-run.sh ~/xonedo
```

### Results of 2026-11-22 (Fedora 45 `kernel-debug` 7.3.4 in qemu, Elite Series 1)

| Run | Result |
|---|---|
| Boot with `mt76x2u` not blacklisted | `mt76x2u` took the `02e6` as a Wi-Fi adapter; unbinding it dropped the dongle off USB until a replug |
| Boot with the blacklist | `xone_dongle` took the dongle, firmware OK |
| First connection | lockdep: `GFP_KERNEL` allocation in softirq (`gip_auth_get_transcript`) → fixed [`44f2c3c`](https://github.com/jeanbottein/xonedo/commit/44f2c3c) |
| Second connection | KASAN: slab-out-of-bounds write in `crypto_sha256_export` (sized with `descsize`, not `statesize`) → fixed [`367658f`](https://github.com/jeanbottein/xonedo/commit/367658f) |

Caveat: handing the dongle between the host's driver and qemu left the chip answering `-121` until a physical replug. Keep the host driver off the dongle (blacklist it for the test) and give qemu a freshly plugged dongle.

## C. Fuzzing

`make -C tests/fuzz run FUZZ_TIME=600` (Linux, clang with libFuzzer).
