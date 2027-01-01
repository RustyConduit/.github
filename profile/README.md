# RustyConduit

**One visual proxy app and single-binary Rust daemons to map routes, block ads, and tunnel over SSH.**

[Website](https://rustyconduit.lazyway.io/) · [Start here (`rusty-conduit-series`)](https://github.com/RustyConduit/rusty-conduit-series) · [Desktop App Releases](https://github.com/RustyConduit/rusty-conduit-gui/releases) · [Blocklists](https://github.com/RustyConduit/rusty-conduit-series/blob/main/docs/BLOCKLISTS.md) · [Docker & Scale-Out](https://github.com/RustyConduit/rusty-conduit-series/blob/main/docs/DOCKER-ADVANCED.md) · [AirSwitch](https://airswitch.lazyway.io/)

> [!IMPORTANT]
> **For development, testing, labs, and homelabs.** These tools are well tested and built
> with care, but nothing here is promised to be production-ready, and **inbound authentication is
> off by default**. Keep them on loopback or a private network you control.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RustyConduit/rusty-conduit-series/main/site/img/gui/gui-topology-light.webp">
  <img src="https://raw.githubusercontent.com/RustyConduit/rusty-conduit-series/main/site/img/gui/gui-topology-dark.webp" alt="RustyConduit Desktop App showing live network topology, throughput sparklines, 1.2 million blocked domains, and SSH tunnels">
</picture>

## Why RustyConduit

- **Visual desktop tray app** — Live traffic topology, Auto Switch routing pipeline with per-rule hit bars, 17 auto-updating GitHub blocklists, visual multi-hop SSH jump chains, 3-node `-L` / `-R` port forward schematics, and an XChaCha20-Poly1305 encrypted vault with zero `~/.ssh` dependence.
- **Single-binary Rust daemons** — The same shared engine runs headless on Linux, macOS, Windows, and multi-arch Docker (`~7–8 MB` RAM idle, `~27 KB` per open tunnel), scaling behind HAProxy when one instance isn't enough.
- **Block ads & trackers for every app** — Deduplicated 2M-domain table in ~25 MB of RAM (~0.1 µs lookup), shared across proxies with live updates and zero dropped connections.
- **Opt-in access control** — Require a username and password from HTTP and SOCKS5 clients, and block private networks with one switch, in the app and in every CLI.
- **Pure-Rust crypto, BSD-3-Clause** — Built on `rustls`, `ring`, and `russh` with zero OpenSSL. Design visually in the desktop app and export clean `config.toml` files for the CLIs.

## Projects

| Project | Role | Get it |
| :--- | :--- | :--- |
| [**rusty-conduit-series**](https://github.com/RustyConduit/rusty-conduit-series) | **Start here:** family overview, use cases, blocklists guide, Docker recipes, and runnable Compose labs | [Website](https://rustyconduit.lazyway.io/) · [Docs](https://github.com/RustyConduit/rusty-conduit-series/tree/main/docs) |
| [**rusty-conduit-gui**](https://github.com/RustyConduit/rusty-conduit-gui) | Native desktop tray app & Manage Window (macOS, Windows, Linux) for Proxies, Auto Switch, blocklists, and SSH Tunnels | [Releases](https://github.com/RustyConduit/rusty-conduit-gui/releases) |
| [**rusty-conduit**](https://github.com/RustyConduit/rusty-conduit) | Single-binary HTTP/HTTPS & SOCKS4/4a/5 direct proxy with blocklists, filters, structured logs, and opt-in MITM | [Releases](https://github.com/RustyConduit/rusty-conduit/releases) · `ghcr.io/rustyconduit/rusty-conduit:2` |
| [**rusty-conduit-ssh**](https://github.com/RustyConduit/rusty-conduit-ssh) | Auto-reconnecting SSH tunnel proxy with a built-in pure-Rust SSH client (or your own OpenSSH), remote DNS, jump hosts, and optional `ssh -R` reverse proxy | [Releases](https://github.com/RustyConduit/rusty-conduit-ssh/releases) · `ghcr.io/rustyconduit/rusty-conduit-ssh:2` |
| [**rusty-conduit-switch**](https://github.com/RustyConduit/rusty-conduit-switch) | Rule-based Auto Switch proxy with failover chains, zero-drop hot reload, and AirSwitch / ZeroOmega `.bak` import | [Releases](https://github.com/RustyConduit/rusty-conduit-switch/releases) · `ghcr.io/rustyconduit/rusty-conduit-switch:2` |
| [**rusty-conduit-engine**](https://github.com/RustyConduit/rusty-conduit-engine) | Shared pure-Rust proxy, routing, blocklist, and MITM library crate underneath every RustyConduit tool | [Releases](https://github.com/RustyConduit/rusty-conduit-engine/releases) |

Pair RustyConduit in your browser with [**AirSwitch**](https://airswitch.lazyway.io/) to switch proxies per site in one click—and import its backups straight into RustyConduit so your rules work outside the browser too.

---

RustyConduit is a personal open-source project by [jpbaking](https://github.com/jpbaking). More projects at **[lazyway.io](https://lazyway.io)**.
