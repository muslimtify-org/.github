<p align="center">
  <a href="https://www.muslimtify.org">
    <img src="assets/banner.png" alt="Muslimtify: daily prayer times, calculated locally, with desktop notifications for Linux and Windows" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://www.muslimtify.org"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://www.muslimtify.org/docs/"><b>Documentation</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/muslimtify-org/muslimtify/releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/muslimtify-org/muslimtify/discussions"><b>Discussions</b></a>
</p>

<p align="center">
  <a href="https://github.com/muslimtify-org/muslimtify/releases/latest"><img src="https://img.shields.io/github/v/release/muslimtify-org/muslimtify?label=release&color=d4a948" alt="Latest release"></a>
  <a href="https://github.com/muslimtify-org/muslimtify/releases"><img src="https://img.shields.io/github/downloads/muslimtify-org/muslimtify/total?color=4f8fa8" alt="Downloads"></a>
  <a href="https://github.com/muslimtify-org/muslimtify/stargazers"><img src="https://img.shields.io/github/stars/muslimtify-org/muslimtify?color=4f8fa8" alt="Stars"></a>
  <img src="https://img.shields.io/badge/platforms-Linux%20%7C%20Windows-0b1a33" alt="Linux and Windows">
</p>

Muslimtify is free, open-source software that helps Muslims keep their five daily prayers on time. It calculates prayer times on your own machine with 21 recognised calculation methods, picks the standard one for your country, and reminds you before the adhan, at the adhan, and after it. There is no account and no tracking.

## Install

| Platform | Command |
| --- | --- |
| Windows | `winget install muslimtify` |
| Arch Linux (AUR) | `yay -S muslimtify` |
| Fedora (COPR) | `sudo dnf copr enable rizukirr/muslimtify && sudo dnf install muslimtify` |
| Debian and Ubuntu (PPA) | `sudo add-apt-repository ppa:rizukirr/muslimtify && sudo apt install muslimtify` |

Installers and binaries for every release are on the [releases page](https://github.com/muslimtify-org/muslimtify/releases/latest). The [getting started guide](https://www.muslimtify.org/docs/) covers setup and building from source.

## Projects

| Project | What it is | Licence |
| --- | --- | --- |
| [**muslimtify**](https://github.com/muslimtify-org/muslimtify) | The desktop app, command line and background service for Linux and Windows. | GPL-3.0 |
| [**libmuslim**](https://github.com/muslimtify-org/libmuslim) | Single-header C libraries for prayer times, the Hijri calendar and time zones. The engine behind Muslimtify. | Apache-2.0 |
| [**libmuslim-rs**](https://github.com/muslimtify-org/libmuslim-rs) | Rust bindings for libmuslim, on [crates.io](https://crates.io/crates/libmuslim-rs). | Apache-2.0 |
| [**libmuslim-dart**](https://github.com/muslimtify-org/libmuslim-dart) | Dart and Flutter bindings for libmuslim, on [pub.dev](https://pub.dev/packages/libmuslim). | Apache-2.0 |
| [**muslimtify-omarchy**](https://github.com/muslimtify-org/muslimtify-omarchy) | A Muslimtify plugin for Omarchy. | MIT |
| [**muslimtify-hyprsimple**](https://github.com/muslimtify-org/muslimtify-hyprsimple) | A Muslimtify plugin for Hyprsimple, minimal Arch Linux and Hyprland dotfiles. | MIT |

## Principles

- **Private by design.** Prayer times are calculated on your device. The only network request is optional location detection, and you can set coordinates by hand instead.
- **Accurate.** Each method follows its published authority, including KEMENAG, JAKIM, MUIS, Umm al-Qura, ISNA and the Muslim World League.
- **Free forever.** No ads, no subscriptions and no data collection.

## Contributing

Muslimtify is built in the open and welcomes contributions. Read the [contributing guide](https://github.com/muslimtify-org/muslimtify/blob/main/CONTRIBUTING.md), report bugs in [Issues](https://github.com/muslimtify-org/muslimtify/issues), and bring questions and ideas to [Discussions](https://github.com/muslimtify-org/muslimtify/discussions). macOS support is the most wanted contribution: if you have a Mac and experience with C, your help is welcome.

<p align="center"><sub>JazakumAllahu khayran to everyone who uses, shares and supports Muslimtify.</sub></p>
