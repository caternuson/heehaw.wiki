## General notes on setting up Quantum Leaps QP Framework.
[[https://www.state-machine.com/qpc/qp_components.jpg]]
* [QP Homepage](https://www.state-machine.com/products/qp/)
* [QPC Repo](https://github.com/QuantumLeaps/qpc) - the C version of QP
* [QPC Reference Manual](https://www.state-machine.com/qpc/)

## Installing Manually
* Download [release zip](https://github.com/QuantumLeaps/qpc/releases)
* Unzip
* Copy to heehaw project folder.
* For Cortex M, only need:
```
\qpc
|- include
|- ports/arm-cm
|- src
```
* reference Makefile: `qpc/examples/arm-cm/blinky_efm32-slstk3401a/qk/gnu/Makefile`
* add required info into `asf4.mk` to be included in main application Makefile

## Installing via Submodule

* Add submodule: `git submodule add https://github.com/QuantumLeaps/qpc.git`
* To set submodule to specific release [see here](https://stackoverflow.com/a/43671967)

