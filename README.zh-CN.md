[English](README.md) | 中文

# dnsyn

[![License](https://img.shields.io/badge/license-Apache--2.0-lightgrey?style=flat-square)](LICENSE)
[![Language](https://img.shields.io/badge/language-Burryn-0057b8?style=flat-square)](https://github.com/omnidirect-org/burryn)

> 使用 [Burryn](https://burryn.ofqfw.org/) 编写的多服务商自托管动态 DNS 客户端：3 种通用协议 + 16 家原生 DNS API、12 语言交互式 TUI、无头 CLI 与守护进程模式。

---

## 特性

- **19 个 DNS 服务商**：Cloudflare、PowerDNS、DuckDNS、Gandi、Porkbun、deSEC、DigitalOcean、Hetzner、Linode、Vultr、Namecheap、GoDaddy、Name.com、阿里云、腾讯云 DNSPod、华为云，以及通用协议 `dyndns2`、`webhook`、`rfc2136`（TSIG）。
- **IP 检测**：公网 HTTP 探测、本机网卡地址读取（`if:<iface>`，基于 POSIX `getifaddrs` / Windows 网卡接口）与静态 IP。
- **交互式 TUI 与无头 CLI**：12 语种 5 标签终端界面、单次 `run --dry-run --json`、`check` 校验，以及支持 `SIGINT` / `SIGTERM` 优雅退出的 `daemon --interval` 守护进程模式。

## 从源码构建

需要 [Burryn](https://github.com/omnidirect-org/burryn) 编译器（`bur`，通过 Cargo/Rust 构建）：

```sh
git clone https://github.com/omnidirect-org/burryn.git
cd burryn/compiler && cargo build --release && cd ../..

git clone https://github.com/omnidirect-org/dnsyn.git
./burryn/compiler/target/release/bur build ./dnsyn/src/main.bur -o dnsyn
```

## 用法

```sh
./dnsyn                                     # 交互终端打开 TUI，非交互环境直接执行同步
./dnsyn ui -c config.json                   # 打开 5 标签交互式 TUI
./dnsyn run -c config.json --dry-run --json # 单次同步并输出 JSON 报告
./dnsyn daemon -c config.json --interval 5m # 按间隔持续运行守护进程
./dnsyn providers                           # 列出全部 19 个内置服务商
```

## 许可证与免责声明

| 路径 | 许可证 |
| --- | --- |
| 代码 | Apache-2.0（[LICENSE](LICENSE)） |
| 文档与其他非代码内容 | CC BY-NC-SA 4.0（[LICENSE-CONTENT](LICENSE-CONTENT)） |

本软件按“原样”提供，不附带任何明示或暗示的担保。完整条款见 [LICENSE](LICENSE)，漏洞报告遵循 [SECURITY.md](SECURITY.md)。
