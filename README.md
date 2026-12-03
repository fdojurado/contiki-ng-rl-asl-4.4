# RL-ASL on Contiki-NG 4.4 (FIT IoT-LAB testbed build)

This repository holds the **FIT IoT-LAB testbed** implementation of the paper
**RL-ASL: A Dynamic Listening Optimization for TSCH Networks Using
Reinforcement Learning** (IEEE Transactions on Mobile Computing, 2026,
doi:[10.1109/TMC.2026.3688437](https://doi.org/10.1109/TMC.2026.3688437)).

The main implementation and the Cooja experiments live in
**[contiki-ng-rl-asl](https://github.com/fdojurado/contiki-ng-rl-asl)**
(Contiki-NG 5.1); start there. This repository is a backport of the same
RL-ASL service, Q-learning agent, TSCH integration and PRIL baseline onto
Contiki-NG **4.4**, which was used to build the firmware for FIT IoT-LAB's
M3 nodes. The protocol logic is the same; only the OS version and a few API
shims differ.

## Where things are (branch `fit-iot-lab`)

| Path | What it is |
|---|---|
| `os/services/rl-asl/` | RL-ASL service and Q-learning agent |
| `os/services/pril/` | PRIL baseline |
| `os/net/mac/tsch/` | Slot-skip hooks and per-slot outcome callback |
| `examples/rl-asl/` | Example application and its glue code |
| `examples/rl-asl/models/` | Pretrained Q-tables used in eval mode |
| `examples/rl-asl/scripts/` | Testbed node mapping (`fit_iot_lab_conf.py`), log processing and plotting |

The M3 board support comes from the `master` branch of
[iot-lab-contiki-ng](https://github.com/fdojurado/iot-lab-contiki-ng/tree/master),
the IoT-LAB platform layer for Contiki-NG 4.4.

## Citation

```bibtex
@article{juradolasso2026rlasl,
  author  = {Jurado-Lasso, F. Fernando and Jurado, J. F.},
  title   = {{RL-ASL}: A Dynamic Listening Optimization for {TSCH} Networks Using Reinforcement Learning},
  journal = {IEEE Transactions on Mobile Computing},
  year    = {2026},
  doi     = {10.1109/TMC.2026.3688437}
}
```

---

## About Contiki-NG

This repository is a fork of [Contiki-NG](https://github.com/contiki-ng/contiki-ng) 4.4. The original README follows.

<img src="https://github.com/contiki-ng/contiki-ng.github.io/blob/master/images/logo/Contiki_logo_2RGB.png" alt="Logo" width="256">

# Contiki-NG: The OS for Next Generation IoT Devices

[![Build Status](https://travis-ci.org/contiki-ng/contiki-ng.svg?branch=master)](https://travis-ci.org/contiki-ng/contiki-ng/branches)
[![Documentation Status](https://readthedocs.org/projects/contiki-ng/badge/?version=master)](https://contiki-ng.readthedocs.io/en/master/?badge=master)
[![license](https://img.shields.io/badge/license-3--clause%20bsd-brightgreen.svg)](https://github.com/contiki-ng/contiki-ng/blob/master/LICENSE.md)
[![Latest release](https://img.shields.io/github/release/contiki-ng/contiki-ng.svg)](https://github.com/contiki-ng/contiki-ng/releases/latest)
[![GitHub Release Date](https://img.shields.io/github/release-date/contiki-ng/contiki-ng.svg)](https://github.com/contiki-ng/contiki-ng/releases/latest)
[![Last commit](https://img.shields.io/github/last-commit/contiki-ng/contiki-ng.svg)](https://github.com/contiki-ng/contiki-ng/commit/HEAD)

Contiki-NG is an open-source, cross-platform operating system for Next-Generation IoT devices. It focuses on dependable (secure and reliable) low-power communication and standard protocols, such as IPv6/6LoWPAN, 6TiSCH, RPL, and CoAP. Contiki-NG comes with extensive documentation, tutorials, a roadmap, release cycle, and well-defined development flow for smooth integration of community contributions.

Unless explicitly stated otherwise, Contiki-NG sources are distributed under
the terms of the [3-clause BSD license](LICENSE.md). This license gives
everyone the right to use and distribute the code, either in binary or
source code format, as long as the copyright license is retained in
the source code.

Contiki-NG started as a fork of the Contiki OS and retains some of its original features.

Find out more:

* GitHub repository: https://github.com/contiki-ng/contiki-ng
* Documentation: https://github.com/contiki-ng/contiki-ng/wiki
* Web site: http://contiki-ng.org
* Nightly testbed runs: https://contiki-ng.github.io/testbed

Engage with the community:

* Gitter: https://gitter.im/contiki-ng
* Twitter: https://twitter.com/contiki_ng
