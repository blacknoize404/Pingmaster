# Pingmaster

> **A desktop monitor for hosts and APIs**: it pings a target on a schedule, shows the live latency
> history and warns you the moment it goes down. It lives in the system tray and stays out of the way.
> It runs on Windows, Linux and macOS.

> **Website**: [barnesinside.is-a.dev/pingmaster](https://barnesinside.is-a.dev/pingmaster/)

> **Documentación en español**: [README.es.md](README.es.md)

<p align="center">
  <img src="docs/images/pingmaster-servers.webp" alt="Pingmaster's server panel: six servers in two groups, one of them down because its certificate has expired" width="90%">
</p>
<p align="center">
  <img src="docs/images/pingmaster-report.webp" alt="Pingmaster's report: 24 hours of latency with availability and outages" width="45%">
  <img src="docs/images/pingmaster-options.webp" alt="Pingmaster's options, by category and with a search box" width="45%">
</p>
<p align="center">
  <img src="docs/images/pingmaster-chart.webp" alt="The chart window with the latency of three hosts and the network speed" width="33%">
  <img src="docs/images/pingmaster-widget.webp" alt="Widget mode: the floating chart without window chrome" width="33%">
  <img src="docs/images/pingmaster-minimal.webp" alt="Minimal view: a strip with latency, network speeds and system readings" width="24%">
</p>

## What it does

- **Continuous monitoring.** Choose a host or API endpoint and Pingmaster probes it on a configurable
  schedule — HTTP, HTTPS, ICMP, a TCP port, a DNS name, or a page that must answer with a given code and text.
- **Many servers at once.** Advanced mode turns the main window into a panel of up to a hundred servers, each
  with its own checks — ping, port, web, certificate and DNS — watched from the outside, with nothing to install
  on them. Outages that arrive together come in a single alert, and any server can have its own desktop widget.
- **Long-term report.** Latency, availability, outages with their likely cause and data usage, exported to PDF or CSV.
- **Latency statistics.** A rolling chart of response times per host, plus the current method and
  response state at a glance.
- **Network speed.** Download and upload speed over the latency chart, measured on the adapter you
  choose: the one that reaches the Internet (automatic), all of them, or a single one — with a button
  to refresh the list of interfaces.
- **Overlay modes.** The chart window shrinks into a floating widget or a minimal readout strip that
  stays on top — lock it and clicks pass straight through (Windows). Both stay out of the taskbar.
- **Latency alerts.** A threshold line on the chart and a sound when responses cross it, with your
  own sounds if you like.
- **Compare and export.** Pin extra hosts on the same chart and download the measurements to CSV.
- **Tray notifications.** Windows balloon notifications and a sound when the host connects or drops,
  so you notice outages without watching the window.
- **Autostart on login**, adjustable window opacity, configurable timeouts, request rate and ping method.
- **It remembers your settings** between runs.

## Download

Get the installer for Windows, the package for your Linux or the disk image for your Mac
from the [releases](https://github.com/blacknoize404/Pingmaster/releases):

| Distribution | Package |
|---|---|
| Windows 10/11 (x64) | `Pingmaster-*-windows-x64-setup.exe` (Inno Setup, per-user install) |
| Debian, Ubuntu and derivatives | `pingmaster_*.deb` (`sudo apt install ./pingmaster_*.deb`) |
| Fedora, openSUSE | `pingmaster-*.rpm` (`sudo dnf install ./pingmaster-*.rpm`) |
| Any other Linux | `pingmaster-*.tar.gz`, with an `install.sh` that installs it for your user without administrator rights |
| macOS (Apple Silicon) | `Pingmaster-*-macos-aarch64.dmg` |
| macOS (Intel) | `Pingmaster-*-macos-x64.dmg` |

Every package brings its own Java runtime — no Java installation needed.

The application is in English and Spanish: it follows the system language, or the one chosen in Options.

> **macOS**: the first time it runs, the system asks for the *local network* permission —
> Pingmaster pings your router to tell whether an outage is your LAN, your ISP or the host.
> Without it that diagnosis just reports less.

## Source

The packages are built from the private `Pingmaster-src` repository with the same pipeline that ships
[MathUtils Studio](https://github.com/blacknoize404/MathUtils-Studio): Maven → ProGuard → jlink →
jpackage → Inno Setup / deb / rpm / dmg. The libraries it uses are public:

- [NetworkUtils](https://github.com/blacknoize404/NetworkUtils) — host latency and network traffic monitoring (Apache-2.0)
- [PersistenceUtils](https://github.com/blacknoize404/PersistenceUtils) — file-based settings (Apache-2.0)
- [BI.Windows.Shell](https://github.com/blacknoize404/BI.Windows.Shell) — Windows dark mode and click-through windows (Apache-2.0)

## Licenses

Pingmaster itself is proprietary, free to use — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) for
the third-party components inside the installers.
