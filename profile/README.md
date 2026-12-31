<div align="center">

<a href="https://github.com/flint-proxy"><img src="https://raw.githubusercontent.com/flint-proxy/.github/main/brand/banner-profile.jpg" alt="Flint: open-source proxy clients and the cores they run on" width="100%"></a>

**English** · [Русский](README.ru.md)

<p>
  <a href="https://github.com/flint-proxy/flint/releases/latest"><img src="https://img.shields.io/github/v/release/flint-proxy/flint?style=flat-square&color=FF6B00&logo=github&label=desktop" alt="Latest desktop release"></a>
  <a href="https://github.com/flint-proxy/flint-android/releases/latest"><img src="https://img.shields.io/github/v/release/flint-proxy/flint-android?style=flat-square&color=FF6B00&logo=android&logoColor=white&label=android" alt="Latest Android release"></a>
  <img src="https://img.shields.io/badge/ads-none-162B3D?style=flat-square" alt="No ads">
  <img src="https://img.shields.io/badge/telemetry-opt--in-162B3D?style=flat-square" alt="Telemetry is opt-in">
  <img src="https://img.shields.io/badge/apps-GPL--3.0-2B6CB0?style=flat-square" alt="The apps are GPL-3.0">
</p>

</div>

Flint connects you to a proxy server of your own or of your provider. It sells nothing and comes with no servers.

## Get it

| Your device | What to install |
| :--- | :--- |
| **macOS, Windows, Linux** | [Flint](https://github.com/flint-proxy/flint/releases/latest), a native window on each system |
| **Android 10+** | [Flint for Android](https://github.com/flint-proxy/flint-android/releases/latest) |
| **Keenetic router** | [XKeen, Flint build](https://github.com/flint-proxy/XKeen#readme) |
| **OpenWrt router** | [Nikki, Flint build](https://github.com/flint-proxy/OpenWrt-nikki#readme) |

## Two cores, one config

Everything above runs on either core, and both read the same `config.yaml`.

- **[mihomo](https://github.com/flint-proxy/mihomo)**, in Go: the default. Upstream releases plus current browser fingerprints and fixes for recent Xray-core servers.
- **[Concord](https://github.com/flint-proxy/concord)**, in Rust: takes less memory, 21 MB against 44 MB in our OpenWrt test.

## For AI agents

`flintctl mcp`, part of the desktop app, lets Claude Code, Codex and other agents run Flint on your computer, and on your Android phone over `adb`. [How to add it](https://github.com/flint-proxy/flint#command-line--ai-agents).

## How the repositories fit together

```mermaid
flowchart LR
  FD["<b>flint</b><br/>macOS · Windows · Linux"]
  FA["<b>flint-android</b><br/>Android"]
  RT["<b>XKeen</b> · <b>OpenWrt-nikki</b><br/>routers"]
  LM["<b>libmihomo-android</b><br/>.aar"]
  LC["<b>libconcord-android</b><br/>.aar"]
  MH["<b>mihomo</b><br/>core in Go"]
  CO["<b>concord</b><br/>core in Rust"]
  UT["<b>utls</b><br/>browser fingerprints"]
  FA --> LM --> MH --> UT
  FA --> LC --> CO
  FD --> MH
  FD --> CO
  RT --> MH
  RT --> CO
```

| Repository | What it is | Upstream |
| :--- | :--- | :--- |
| [flint](https://github.com/flint-proxy/flint) | Desktop client: AppKit, WPF and GTK 4 over one Go engine | |
| [flint-android](https://github.com/flint-proxy/flint-android) | Android client: Flutter and Kotlin | based on [FlClash](https://github.com/chen08209/FlClash) |
| [concord](https://github.com/flint-proxy/concord) | Core in Rust | fork of [concord-net/concord](https://github.com/concord-net/concord) |
| [mihomo](https://github.com/flint-proxy/mihomo) | Core in Go | fork of [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) |
| [utls](https://github.com/flint-proxy/utls) | TLS fingerprints for mihomo | fork of [MetaCubeX/utls](https://github.com/MetaCubeX/utls) |
| [libmihomo-android](https://github.com/flint-proxy/libmihomo-android) | mihomo as an Android library, for any GPL-3.0 app | |
| [libconcord-android](https://github.com/flint-proxy/libconcord-android) | Concord as an Android library, for any GPL-3.0 app | |
| [XKeen](https://github.com/flint-proxy/XKeen) | XKeen with a choice of core | fork of [jameszeroX/XKeen](https://github.com/jameszeroX/XKeen) |
| [OpenWrt-nikki](https://github.com/flint-proxy/OpenWrt-nikki) | Nikki with packages of two more cores | fork of [nikkinikki-org/OpenWrt-nikki](https://github.com/nikkinikki-org/OpenWrt-nikki) |

The forks follow their upstream: what it takes or does better is dropped here.

## Found a problem?

Open an issue in [flint](https://github.com/flint-proxy/flint/issues) or [flint-android](https://github.com/flint-proxy/flint-android/issues). For a vulnerability, use **Security › Report a vulnerability** of the repository instead.
