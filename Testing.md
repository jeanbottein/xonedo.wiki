# Testing

CI builds `master` against every kernel series from 6.5 to 7.4 and runs the fuzzers, but it can't plug in a dongle. This page says what ran on real hardware, and what still has to.

Test setup: a `045e:02e6` and a `045e:02fe` dongle, Elite Series 1 and Series pads, Bazzite. Note the commit you tested (`git log -1 --oneline`) with each result.

## Status

| Change | Ran on hardware |
|---|---|
| Warm start: WLAN reset, RX drain, radio stop ([`566c823`](https://github.com/jeanbottein/xonedo/commit/566c823), [`1fd024b`](https://github.com/jeanbottein/xonedo/commit/1fd024b)) | yes: upload stalls 3 in 13 → 0 in 180+ warm loads; daily use since November |
| Confirmed MCU commands ([`746ad79`](https://github.com/jeanbottein/xonedo/commit/746ad79)) | yes: daily use since 2026-11-28, warm reloads, `failed 0` |
| Self-reset forgets clients and pairing ([`0ff5fb9`](https://github.com/jeanbottein/xonedo/commit/0ff5fb9)) | yes: a real self-reset on 2026-11-30, pad back in 4 s, pairing off after 60 s |
| Auth callback under `drv_lock` ([`f0e83fc`](https://github.com/jeanbottein/xonedo/commit/f0e83fc)) | yes: 3 connections on 2026-11-30, also under the debug kernel |
| OUT buffer error paths ([`d9de4bc`](https://github.com/jeanbottein/xonedo/commit/d9de4bc)) | yes: battery pull, switch-off and unplug while rumbling, no kernel warning |
| Rumble timer after remove ([`44b42f4`](https://github.com/jeanbottein/xonedo/commit/44b42f4)) | yes: on the host and under the debug kernel (2026-11-30), no report |
| Auth: sleeping allocation, heap overflow ([`da1929d`](https://github.com/jeanbottein/xonedo/commit/da1929d)) | yes: found under the debug kernel, and the fix re-run there on 2026-11-30: 3 connections, no report |
| `disable_rumble` ([`920963f`](https://github.com/jeanbottein/xonedo/commit/920963f), [`1389d58`](https://github.com/jeanbottein/xonedo/commit/1389d58)) | no |
| `make install` downloads the firmware ([`542192e`](https://github.com/jeanbottein/xonedo/commit/542192e)) | no |
| Shutdown hook on 6.6.157+ ([`54c4c38`](https://github.com/jeanbottein/xonedo/commit/54c4c38)) | no (we run 7.x) |
| New dongle `02fe` on `xone_dongle` ([`8624e45`](https://github.com/jeanbottein/xonedo/commit/8624e45)) | yes: firmware load, pairing, connection, rumble (2026-11-30) |
| Chunked header with offset 0 ([`cf543d9`](https://github.com/jeanbottein/xonedo/commit/cf543d9)) | smoke test only (2026-12-02): pad connects, authentication with a chunked host send, rumble, no warning. The resend from offset 0 it fixes wasn't reproduced; the encoding was checked in userspace before and after the fix |
| Reset after a resume unless a pad connected ([`26fc93f`](https://github.com/jeanbottein/xonedo/commit/26fc93f), #33) | yes: 19 resumes on `experimental` (2026-11-30 → 12-07), 15 resets, no deaf dongle; at least 5 checked with a pad (back in 3–4 s); `master` build smoke test with one resume (2026-12-07) |
| `xone_mtnet` (opt-in for the `02fe`) | not yet |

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
10. **Suspend (S3), 3 times.** **Pass:** after resume the pad reconnects without a replug, no `init radio failed`. With the pad off before the sleep and used to wake the PC, the log shows `after resume: resetting the dongle` and the pad connects a few seconds later (#33).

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
| First connection | lockdep: `GFP_KERNEL` allocation in softirq (`gip_auth_get_transcript`) → fixed [`da1929d`](https://github.com/jeanbottein/xonedo/commit/da1929d) |
| Second connection | KASAN: slab-out-of-bounds write in `crypto_sha256_export` (sized with `descsize`, not `statesize`) → fixed [`da1929d`](https://github.com/jeanbottein/xonedo/commit/da1929d) |

### Results of 2026-11-30 (same VM, `master`)

| Step | Result |
|---|---|
| 2.1–2.3: three authenticated connections | OK: no KASAN, lockdep or other report (the 2026-11-22 auth bugs are fixed) |
| 3a, 3c: rumble while the driver powers the pad off / the batteries are pulled | OK, no report |
| 3b: rumble, then the pad switched off by hand | no report; the pad dropped and reconnected by itself mid-handshake, before the prompt |
| 1: warm reloads | not usable in the VM: the passthrough lost the chip mid-upload (`-121`). Warm reloads are checked on the host instead |

Lockdep stayed on for the whole run (no report at all).

Caveat: handing the dongle between the host's driver and qemu left the chip answering `-121` until a physical replug. Keep the host driver off the dongle (blacklist it for the test) and give qemu a freshly plugged dongle.

## C. Fuzzing

`make -C tests/fuzz run FUZZ_TIME=600` (Linux, clang with libFuzzer).
