# Fork history: what changed since the fork, and why

- **Fork point:** OpenGamingCollective/xonedo `master` at [`982cbcb`](https://github.com/jeanbottein/xonedo/commit/982cbcb) (2026-03-15). That tree already had wired support removed.
- **Today:** `master` has the community's fixes and ours as a clean history: no back-and-forth, no docs in the tree. The older working line `main` (formerly `supermcuack`) kept every step and is being retired.

## Timeline

| When | What |
|---|---|
| 2026-10-23 | First warm-start fixes (on top of upstream xonedo#12: full firmware load after an MCU reset) |
| 2026-11-02 | Root causes found for the dongle dying after a warm restart and for controllers stuck pairing. Two candidate fixes: a minimal one and confirmed firmware commands |
| 2026-11-12 | One build with every fix plus the open community PRs from dlundqvist/xone; hub issue #8 |
| 2026-11-22 | Review of the whole driver (13 fixes), fuzzing harnesses, a Fedora `kernel-debug` run (two auth bugs), install fixes. Driver-wide fixes sent upstream as OpenGamingCollective/xonedo#13 to #16 |
| 2026-11-28 | Self-reset cleanup; CI across kernels 6.5 to 7.4 plus fuzzing; `make install` downloads Microsoft's firmware again |
| 2026-11-29 | Community review: three fixes and `disable_rumble` taken from dlundqvist/xone contributors |
| 2026-11-30 | The built-but-not-run fixes run on the dongle and pass. `master` becomes the default branch, with a clean history |

## Decisions

### 1. Warm start: fix the cause, keep a safety net

**Problem.** When USB power survives a reboot, resume or driver reload, the dongle's MT7612U chip still runs the old firmware. The firmware upload then stalled about 3 times in 13 (the dongle stopped answering on USB until replugged). About 1 session in 10, the firmware also ignored the client-address write, and the controller re-associated forever ("stuck pairing").

**What we did** (the same as mainline `mt76x2u` and MediaTek's reference driver):

- Before a warm firmware load, reset and power up the WLAN block, then stop RX and drain both bulk-IN endpoints ([`77301ce`](https://github.com/jeanbottein/xonedo/commit/77301ce), [`6d47707`](https://github.com/jeanbottein/xonedo/commit/6d47707)). Upload stalls went from 3 in 13 to 0 in 180+.
- Stop the radio on unload, shutdown and restart ([`9fbc7d6`](https://github.com/jeanbottein/xonedo/commit/9fbc7d6)).
- No pairing channel scan on `02e6` ([`93edd2b`](https://github.com/jeanbottein/xonedo/commit/93edd2b)).
- Read the client address back from the WCID table, and reset the dongle if the firmware ignored it ([`c1d84b6`](https://github.com/jeanbottein/xonedo/commit/c1d84b6), [`175437b`](https://github.com/jeanbottein/xonedo/commit/175437b)). The reset also forgets clients and pairing state ([`66be973`](https://github.com/jeanbottein/xonedo/commit/66be973)); before that, the LED could keep blinking until shutdown and leave ghost client slots.
- Confirmed firmware commands ([`3ea4da7`](https://github.com/jeanbottein/xonedo/commit/3ea4da7)): number each command, send them one at a time, wait for the answer and resend, as mainline `mt76x02u` does. xone and xow always sent sequence 0 and ignored the answers. The read-back stays as a safety net: we still don't know why the address write was lost.

**Tried and dropped:** clearing stale WCID entries at radio init, as mainline does. On the `02e6` it hung the chip on cold starts, then on warm reloads after one. It's not in `master`. Upstream's variant (dlundqvist/xone#240) is an open experiment.

### 2. Debug lines stay off the default build

The `xone-fix:` log lines (firmware loads, connection times, MCU stats, every time a safety net acts) are only compiled in with `make debug` / `make install-debug`. Read them with `journalctl -k | grep xone-fix`.

### 3. Take the community's open PRs instead of waiting for them

Upstream activity on the dongle was low, so `master` carries open dlundqvist/xone PRs, with their original authors:

| PR | What |
|---|---|
| #235 | `xone_mtnet`: the new dongle (`02fe`) on the kernel's `mt76x2u` and linux-firmware, wake on wireless (**never run here: no `02fe`**) |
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
| #238 | `disable_rumble` module parameter ([`fa57fe0`](https://github.com/jeanbottein/xonedo/commit/fa57fe0)) |

And from gabrielaguiar96 (2026-11-29): OUT buffer error paths ([`7293ba2`](https://github.com/jeanbottein/xonedo/commit/7293ba2)), and the auth callback racing a driver unbind ([`53bbded`](https://github.com/jeanbottein/xonedo/commit/53bbded)).

Skipped: #233 and #225 (already covered), #193 (overlaps our reset fixes), #224 (changes pairing, has `#define CONFIG_PM`), #200 (needs its own port), #228/#205 (wired only), #234 (not relevant).

### 4. Review the whole driver, not just the dongle

A code review, the fuzzer and a debug kernel found 13 bugs across the driver:

- **bus:** a double free ([`7e8a0fe`](https://github.com/jeanbottein/xonedo/commit/7e8a0fe)), leaked half-connected clients ([`789195b`](https://github.com/jeanbottein/xonedo/commit/789195b)), a chunked-send race ([`5ef2038`](https://github.com/jeanbottein/xonedo/commit/5ef2038)), a lock re-initialised while held ([`257be00`](https://github.com/jeanbottein/xonedo/commit/257be00)), an unaligned read ([`ec8522f`](https://github.com/jeanbottein/xonedo/commit/ec8522f), found by the fuzzer).
- **dongle:** a lost OUT URB ([`11225bf`](https://github.com/jeanbottein/xonedo/commit/11225bf)), a 5 s wait on unplug ([`eb3d844`](https://github.com/jeanbottein/xonedo/commit/eb3d844)).
- **auth:** the session key was logged ([`85f80a3`](https://github.com/jeanbottein/xonedo/commit/85f80a3)); a sleeping allocation in the RX path ([`44f2c3c`](https://github.com/jeanbottein/xonedo/commit/44f2c3c), found by lockdep); a heap overflow on every authenticated connection ([`367658f`](https://github.com/jeanbottein/xonedo/commit/367658f), found by KASAN).
- **gamepad/headset:** a rumble use-after-free ([`72631e5`](https://github.com/jeanbottein/xonedo/commit/72631e5)), a capture buffer overflow ([`20e45e5`](https://github.com/jeanbottein/xonedo/commit/20e45e5)), a remove race ([`3531589`](https://github.com/jeanbottein/xonedo/commit/3531589)).
- [`0480c52`](https://github.com/jeanbottein/xonedo/commit/0480c52) explains in code comments what was deliberately left alone.

These were sent upstream as OpenGamingCollective/xonedo#13 to #16, which stay open.

### 5. Install: no surprises on the old dongle

- `mt76x2u` is blacklisted again and loaded by udev only for `02fe` ([`2a87e31`](https://github.com/jeanbottein/xonedo/commit/2a87e31)). Without the blacklist, `mt76x2u` took the `02e6` as a Wi-Fi adapter (reproduced in a VM), and unbinding it dropped the dongle off USB.
- `xpad` is no longer blacklisted: this tree has no wired driver.
- `make install` downloads Microsoft's firmware again for `02e6` and the built-in dongles ([`4700289`](https://github.com/jeanbottein/xonedo/commit/4700289)). After #235 it had silently stopped.

### 6. Test what we can't test by hand

- `tests/fuzz`: libFuzzer harnesses for the GIP parser and headset capture, with ASan and UBSan ([`a98e649`](https://github.com/jeanbottein/xonedo/commit/a98e649)). They find the old double free and overflow within minutes; about 1.3 billion inputs ran clean after the fixes.
- CI builds against the newest headers of every kernel series from 6.5 to 7.4 with `-Werror`, and fuzzes on each push. It caught two kernel API breaks: `skb_unshare()` is gone in 7.4 ([`3c30e6d`](https://github.com/jeanbottein/xonedo/commit/3c30e6d)), and the drvwrap removal was backported in 6.6.157 ([`1cb4b9f`](https://github.com/jeanbottein/xonedo/commit/1cb4b9f)).
- `tests/hardware`: a script that runs the dongle under Fedora's `kernel-debug` (KASAN, lockdep). See [[Testing]].
