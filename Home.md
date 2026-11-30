# xonedo (jeanbottein fork)

A Linux driver for the **Xbox Wireless Adapter**, based on [OpenGamingCollective/xonedo](https://github.com/OpenGamingCollective/xonedo), itself the wireless-only branch of [dlundqvist/xone](https://github.com/dlundqvist/xone), the maintained successor of medusalix's `xone`.

The goal: the best Linux driver for the wireless adapter. Warm-start and pairing fixes, a review of the whole driver, the useful open community PRs, fuzzing, and CI across kernels 6.5 to 7.4.

## Branches

- **`master`** (default): what we recommend using. Community fixes and ours, each tested on real hardware or very safe. One topic per commit, no documentation in the tree.
- **`experimental`**: ideas being tried out. Each one has an issue labelled [`experiment`](https://github.com/jeanbottein/xonedo/issues?q=label%3Aexperiment).
- `upstream/*`: the branches behind the PRs sent to OpenGamingCollective/xonedo (#13 to #16).

## Pages

- [[Fork history]]: what changed since the fork, and why.
- [[Testing]]: what was checked and how, and the checks still to run on real hardware.
- Experiments in progress: [issues labelled `experiment`](https://github.com/jeanbottein/xonedo/issues?q=label%3Aexperiment).

## Test hardware

One `045e:02e6` dongle (the original adapter), Elite Series 1 and Series controllers, Bazzite (Fedora) on kernels 7.2 and 7.3. No `02fe` dongle: `xone_mtnet` has never run here. Reports from other dongles are welcome in [issue #8](https://github.com/jeanbottein/xonedo/issues/8).
