English | [中文](README.zh-CN.md)

# dnsyn

[![License](https://img.shields.io/badge/license-Apache--2.0-lightgrey?style=flat-square)](LICENSE)
[![Language](https://img.shields.io/badge/language-Burryn-0057b8?style=flat-square)](https://github.com/omnidirect-org/burryn)

> Multi-provider, self-hosted dynamic DNS client written in [Burryn](https://burryn.ofqfw.org/): 3 generic protocols + 16 native DNS APIs, a 12-language interactive TUI, headless CLI/daemon modes, and zero runtime bloat.

---

## Features

- **19 DNS providers**: Cloudflare, PowerDNS, DuckDNS, Gandi, Porkbun, deSEC, DigitalOcean, Hetzner, Linode, Vultr, Namecheap, GoDaddy, Name.com, Aliyun, Tencent DNSPod, Huawei Cloud, plus generic `dyndns2`, `webhook`, and `rfc2136` (TSIG).
- **IP detection**: Public HTTP probes, local network interface addresses (`if:<iface>` via POSIX `getifaddrs` / Windows adapters), and static IP overrides.
- **Interactive TUI & Headless CLI**: 5-tab terminal UI in 12 languages (`en`, `zh-CN`, `zh-TW`, `ja`, `ko`, `de`, `fr`, `it`, `es`, `pt-BR`, `pl`, `ru`), single-shot `run --dry-run --json`, `check`, and `daemon --interval` with `SIGINT` / `SIGTERM` graceful stop.

## Build from Source

Requires the [Burryn](https://github.com/omnidirect-org/burryn) compiler (`bur`, built with Cargo/Rust):

```sh
git clone https://github.com/omnidirect-org/burryn.git
cd burryn/compiler && cargo build --release && cd ../..

git clone https://github.com/omnidirect-org/dnsyn.git
./burryn/compiler/target/release/bur build ./dnsyn/src/main.bur -o dnsyn
```

## Usage

```sh
./dnsyn                                     # Open TUI (TTY) or run sync (non-TTY)
./dnsyn ui -c config.json                   # Open interactive 5-tab TUI
./dnsyn run -c config.json --dry-run --json # Single sync cycle with JSON report
./dnsyn daemon -c config.json --interval 5m # Continuous daemon mode
./dnsyn providers                           # List all 19 built-in providers
```

## License & Disclaimer

| Path | License |
| --- | --- |
| Code | Apache-2.0 ([LICENSE](LICENSE)) |
| Documentation and other non-code content | CC BY-NC-SA 4.0 ([LICENSE-CONTENT](LICENSE-CONTENT)) |

This software is provided "as is", without warranty of any kind, express or implied. See [LICENSE](LICENSE) for full terms and [SECURITY.md](SECURITY.md) for vulnerability reporting.
