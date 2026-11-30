# xonedo (jeanbottein fork)

A Linux driver for the **Xbox Wireless Adapter**, based on [OpenGamingCollective/xonedo](https://github.com/OpenGamingCollective/xonedo), itself the wireless-only branch of [dlundqvist/xone](https://github.com/dlundqvist/xone), the maintained successor of medusalix's `xone`.

The goal: the best Linux driver for the wireless adapter. Warm-start and pairing fixes, a review of the whole driver, the useful open community PRs, fuzzing, and CI across kernels 6.5 to 7.4.

## Branches

- **`master`** (default): what we recommend using. Community fixes and ours, one topic per commit, no documentation in the tree. Tested on the `02e6`; see [[Testing]] for what ran on hardware and what was only built.
- **`experimental`**: ideas being tried out. Each one has an issue labelled [`experiment`](https://github.com/jeanbottein/xonedo/issues?q=label%3Aexperiment).
- `upstream/*`: the branches behind the PRs sent to OpenGamingCollective/xonedo ([#13](https://github.com/OpenGamingCollective/xonedo/pull/13) to [#16](https://github.com/OpenGamingCollective/xonedo/pull/16)).

## Pages

- [[Fork history]]: what changed since the fork, and why.
- [[Testing]]: what was checked and how, and the checks still to run on real hardware.
- Solved problems, one per symptom: [issues labelled `fixed`](https://github.com/jeanbottein/xonedo/issues?q=label%3Afixed).
- Community PRs taken into `master`, with credits: [#25](https://github.com/jeanbottein/xonedo/issues/25).
- Experiments in progress: [issues labelled `experiment`](https://github.com/jeanbottein/xonedo/issues?q=label%3Aexperiment).

## Reporting a problem

Open an [issue](https://github.com/jeanbottein/xonedo/issues/new) with your dongle's USB ID (`lsusb | grep 045e`), your kernel (`uname -r`), and `journalctl -k -b | grep -E 'xone|gip'`. A `make debug` build adds `xone-fix:` lines that help a lot.

## Test hardware

A `045e:02e6` dongle (the original adapter) and, since 2026-11-30, a `045e:02fe` (the slim one), Elite Series 1 and Series controllers, Bazzite (Fedora) on kernels 7.2 and 7.3. `xone_mtnet` (an opt-in alternative for the `02fe`) hasn't run here yet. Reports from other dongles are welcome in [issue #8](https://github.com/jeanbottein/xonedo/issues/8).
