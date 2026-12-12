# RustyConduit

Small, fast HTTP/HTTPS and SOCKS4/4a/5 proxies written in Rust — run them direct, over SSH, or by rules, with a desktop app on top. Built for development, testing, and homelabs.

🌐 **Site:** [rustyconduit.lazyway.io](https://rustyconduit.lazyway.io/)

## Start here

👉 **[rusty-conduit-series](https://github.com/RustyConduit/rusty-conduit-series)** — overview of the whole family, plus Docker Compose recipes from a single proxy up to an HAProxy scale-out.

## Projects

| Project | What it does |
| --- | --- |
| [rusty-conduit](https://github.com/RustyConduit/rusty-conduit) | Single-binary proxy server with zero caching, destination allow/block lists, and opt-in pure-Rust HTTPS MITM inspection. |
| [rusty-conduit-ssh](https://github.com/RustyConduit/rusty-conduit-ssh) | Forward proxy over an auto-reconnecting `ssh -D` tunnel, with remote DNS and an optional `ssh -R` reverse proxy. |
| [rusty-conduit-switch](https://github.com/RustyConduit/rusty-conduit-switch) | Auto Switch proxy: rule-based routing to upstream proxies with failover chains, hot-reload, and AirSwitch/SwitchyOmega import. |
| [rusty-conduit-gui](https://github.com/RustyConduit/rusty-conduit-gui) | Cross-platform tray app and Manage Window for the whole family, with an encrypted vault (Tauri v2, Svelte 5, Rust). |
| [rusty-conduit-engine](https://github.com/RustyConduit/rusty-conduit-engine) | The shared library underneath: proxy engine, rule-based routing, and optional HTTPS MITM on rustls — no OpenSSL. |

---

RustyConduit is a personal project by [jpbaking](https://github.com/jpbaking). More of my work: **[lazyway.io](https://lazyway.io)**
