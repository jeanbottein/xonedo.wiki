# Fork history: what changed since the fork, and why

- **Fork point:** OpenGamingCollective/xonedo `master` at [`982cbcb`](https://github.com/jeanbottein/xonedo/commit/982cbcb) (2026-03-15). That tree already had wired support removed.
- **Today:** `master` has the community's fixes and ours as a clean history: no back-and-forth, no docs in the tree. The older working line `main` (formerly `supermcuack`) kept every step; it was retired on 2026-11-30 (its docs are this wiki).

## Timeline

| When | What |
|---|---|
| 2026-10-23 | First warm-start fixes (on top of upstream xonedo#12: full firmware load after an MCU reset) |
| 2026-11-02 | Root causes found for the dongle dying after a warm restart and for controllers stuck pairing. Two candidate fixes: a minimal one and confirmed firmware commands |
| 2026-11-12 | One build with every fix plus the open community PRs from dlundqvist/xone; hub issue #8 |
| 2026-11-22 | Review of the whole driver (13 fixes), fuzzing harnesses, a Fedora `kernel-debug` run (two auth bugs), install fixes. Driver-wide fixes sent upstream as OpenGamingCollective/xonedo#13 to #16 |
| 2026-11-28 | Self-reset cleanup; CI across kernels 6.5 to 7.4 plus fuzzing; `make install` downloads Microsoft's firmware again |
| 2026-11-29 | Community review: three fixes and `disable_rumble` taken from dlundqvist/xone contributors |
| 2026-11-30 | The built-but-not-run fixes run on the dongle and pass. `master` becomes the default branch, with a clean history. The new dongle (`02fe`) goes back to `xone_dongle`; `xone_mtnet` becomes opt-in |
| 2026-12-02 | A Rust port of the GIP parser is tried and parked (issue #30); the one bug it found, chunked headers with offset 0 sent without their offset byte, is fixed in C ([`cf543d9`](https://github.com/jeanbottein/xonedo/commit/cf543d9)) |
| 2026-12-07 | The dongle resets itself after a resume unless a pad connected during it, which cures the deaf radio after about one resume in three (#33, [`26fc93f`](https://github.com/jeanbottein/xonedo/commit/26fc93f)) |

## Decisions

### 1. Warm start: fix the cause, keep a safety net

**Problem.** When USB power survives a reboot, resume or driver reload, the dongle's MT7612U chip still runs the old firmware. The firmware upload then stalled about 3 times in 13 (the dongle stopped answering on USB until replugged). About 1 session in 10, the firmware also ignored the client-address write, and the controller re-associated forever ("stuck pairing").

**What we did** (the same as mainline `mt76x2u` and MediaTek's reference driver):

- Before a warm firmware load, reset and power up the WLAN block, then stop RX and drain both bulk-IN endpoints ([`566c823`](https://github.com/jeanbottein/xonedo/commit/566c823)). Upload stalls went from 3 in 13 to 0 in 180+. A later test (2026-12-07, #20) points to stopping RX as the part that cures the stall; the drain stays as a safety net.
- Stop the radio on unload, shutdown and restart ([`1fd024b`](https://github.com/jeanbottein/xonedo/commit/1fd024b)).
- No pairing channel scan on `02e6` ([`bdb9177`](https://github.com/jeanbottein/xonedo/commit/bdb9177)).
- Read the client address back from the WCID table, and reset the dongle if the firmware ignored it ([`8aa54cc`](https://github.com/jeanbottein/xonedo/commit/8aa54cc)). The reset also forgets clients and pairing state ([`0ff5fb9`](https://github.com/jeanbottein/xonedo/commit/0ff5fb9)); before that, the LED could keep blinking until shutdown and leave ghost client slots.
- Confirmed firmware commands ([`746ad79`](https://github.com/jeanbottein/xonedo/commit/746ad79)): number each command, send them one at a time, wait for the answer and resend, as mainline `mt76x02u` does. xone and xow always sent sequence 0 and ignored the answers. The read-back stays as a safety net: we still don't know why the address write was lost.

**Tried and dropped:** clearing stale WCID entries at radio init, as mainline does. On the `02e6` it hung the chip on cold starts, then on warm reloads after one. It's not in `master`. Upstream's variant (dlundqvist/xone#240) is an open experiment.

### 2. Debug lines stay off the default build

The `xone-fix:` log lines (firmware loads, connection times, MCU stats, every time a safety net acts) are only compiled in with `make debug` / `make install-debug`. Read them with `journalctl -k | grep xone-fix`.

### 3. Take the community's open PRs instead of waiting for them

Upstream activity on the dongle was low, so `master` carries open dlundqvist/xone PRs, with their original authors:

| PR | What |
|---|---|
| #235 | `xone_mtnet`: the new dongle (`02fe`) on the kernel's `mt76x2u` and linux-firmware, wake on wireless. **Opt-in** (`install/mtnet/install.sh`), not run here yet |
| #236 | headset: build on Linux 7.4 |
| #231 | `system_percpu_wq`; firmware/hardware version in sysfs |
| #216 | restore radio power mode and calibration after resume |
| #230 | headset mic mute button; PCM periods in bytes |
| #229 | Elite Series 2 reports its Bluetooth PID, so Steam sees the paddles |
| #208 | skip the 700 ms sleep for non-primary clients (chatpad) |
| #212 | SteamOS: install headers for the running kernel |
| #204 | `from_timer` compatibility (only the guard; its `hrtimer_setup()` hunk broke kernels before 6.15) |
| #214 | CI compile test |
| #189 | trigger rumble by pressure (from xpadneo), off by default |
| #238 | `disable_rumble` module parameter ([`920963f`](https://github.com/jeanbottein/xonedo/commit/920963f)) |

And from gabrielaguiar96 (2026-11-29): OUT buffer error paths ([`d9de4bc`](https://github.com/jeanbottein/xonedo/commit/d9de4bc)), and the auth callback racing a driver unbind ([`f0e83fc`](https://github.com/jeanbottein/xonedo/commit/f0e83fc)).

Skipped: #233 and #225 (already covered), #193 (overlaps our reset fixes), #224 (changes pairing, has `#define CONFIG_PM`), #200 (needs its own port), #228/#205 (wired only), #234 (not relevant).

### 4. Review the whole driver, not just the dongle

A code review, the fuzzer and a debug kernel found 13 bugs across the driver:

- **bus:** a double free ([`771ae02`](https://github.com/jeanbottein/xonedo/commit/771ae02)), leaked half-connected clients ([`302b64f`](https://github.com/jeanbottein/xonedo/commit/302b64f)), a chunked-send race ([`a28fe6a`](https://github.com/jeanbottein/xonedo/commit/a28fe6a)), a lock re-initialised while held ([`ca2404f`](https://github.com/jeanbottein/xonedo/commit/ca2404f)), an unaligned read ([`8aee7f5`](https://github.com/jeanbottein/xonedo/commit/8aee7f5), found by the fuzzer).
- **dongle:** a lost OUT URB ([`9f91597`](https://github.com/jeanbottein/xonedo/commit/9f91597)), a 5 s wait on unplug ([`a583006`](https://github.com/jeanbottein/xonedo/commit/a583006)).
- **auth:** the session key was logged ([`d09ff23`](https://github.com/jeanbottein/xonedo/commit/d09ff23)); a sleeping allocation in the RX path ([`da1929d`](https://github.com/jeanbottein/xonedo/commit/da1929d), found by lockdep); a heap overflow on every authenticated connection ([`da1929d`](https://github.com/jeanbottein/xonedo/commit/da1929d), found by KASAN).
- **gamepad/headset:** a rumble use-after-free ([`44b42f4`](https://github.com/jeanbottein/xonedo/commit/44b42f4)), a capture buffer overflow ([`c1cecf8`](https://github.com/jeanbottein/xonedo/commit/c1cecf8)), a remove race ([`43a162f`](https://github.com/jeanbottein/xonedo/commit/43a162f)).
- [`c4c3adf`](https://github.com/jeanbottein/xonedo/commit/c4c3adf) explains in code comments what was deliberately left alone.

These were sent upstream as OpenGamingCollective/xonedo [#13](https://github.com/OpenGamingCollective/xonedo/pull/13) to [#16](https://github.com/OpenGamingCollective/xonedo/pull/16), which stay open.

### 5. Every dongle on `xone_dongle`; `xone_mtnet` opt-in

#235 had moved the new dongle (`02fe`) off `xone_dongle` and made `make install` set up `xone_mtnet` for it, an untested path; without that setup the dongle had no driver. Since 2026-11-30, `xone_dongle` claims the `02fe` again, as upstream does, so every dongle gets the warm-start and pairing fixes ([`8624e45`](https://github.com/jeanbottein/xonedo/commit/8624e45)). `xone_mtnet` stays available: `sudo ./install/mtnet/install.sh`, then replug.

### 6. Install: no surprises on the old dongle

- `mt76x2u` is blacklisted again and loaded by udev only for `02fe` ([`0da198a`](https://github.com/jeanbottein/xonedo/commit/0da198a)). Without the blacklist, `mt76x2u` took the `02e6` as a Wi-Fi adapter (reproduced in a VM), and unbinding it dropped the dongle off USB.
- `xpad` is no longer blacklisted: this tree has no wired driver.
- `make install` downloads Microsoft's firmware again for `02e6` and the built-in dongles ([`542192e`](https://github.com/jeanbottein/xonedo/commit/542192e)). After #235 it had silently stopped.

### 7. Test what we can't test by hand

- `tests/fuzz`: libFuzzer harnesses for the GIP parser and headset capture, with ASan and UBSan ([`faef7c1`](https://github.com/jeanbottein/xonedo/commit/faef7c1)). They find the old double free and overflow within minutes; about 1.3 billion inputs ran clean after the fixes.
- CI builds against the newest headers of every kernel series from 6.5 to 7.4 with `-Werror`, and fuzzes on each push. It caught two kernel API breaks: `skb_unshare()` is gone in 7.4 ([`54c4c38`](https://github.com/jeanbottein/xonedo/commit/54c4c38)), and the drvwrap removal was backported in 6.6.157 ([`54c4c38`](https://github.com/jeanbottein/xonedo/commit/54c4c38)).
- `tests/hardware`: a script that runs the dongle under Fedora's `kernel-debug` (KASAN, lockdep). See [[Testing]].
