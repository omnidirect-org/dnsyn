# Security Policy / 安全策略

Reports are accepted in **English or Chinese**.

报告接受**英文或中文**。

## Supported versions / 支持的版本

Only the latest release is supported.

只支持最新发布版本。

## Reporting a vulnerability / 报告漏洞

**Do not open a public issue for security vulnerabilities.**

**不要为安全漏洞开公开 issue。**

Use GitHub's private vulnerability reporting:

改用 GitHub 的私密漏洞报告功能：

1. Open the **Security** tab of this repository. / 进入本仓库的 **Security** 标签页。
2. Click **Report a vulnerability**. / 点击 **Report a vulnerability**。

This keeps the report private until a fix is available.

这样在修复发布前，报告将保持私密。

> **Note:** This is a hobby project maintained in spare time. While security reports are taken seriously, **response time is not guaranteed**.

> **注意：** 这是一个利用业余时间维护的兴趣项目。安全报告会被认真对待，但**不承诺响应时间**。

## Scope / 范围

dnsyn stores DNS provider credentials (or references environment variables via `env:VAR_NAME`) and updates DNS records over the network across its supported generic protocols (`dyndns2`, `webhook`, `rfc2136` with TSIG) and native provider APIs.
Security-sensitive areas include, but are not limited to:

dnsyn 保存 DNS 服务商凭据（或通过 `env:VAR_NAME` 引用环境变量），并通过网络向支持的通用协议（`dyndns2`、`webhook`、`rfc2136` + TSIG）与原生服务商 API 更新 DNS 记录。
安全敏感面包括但不限于：

- **Credential storage** — provider tokens, keys, and TSIG secrets may be referenced via `env:VAR_NAME` or stored in `config.json` (written atomically with file mode `0600`).

  凭据存储 — 服务商令牌、密钥与 TSIG 密钥可通过 `env:VAR_NAME` 引用，或保存在 `config.json` 中（以文件权限 `0600` 原子写入）。
- **DNS updates** — record creation and updates against configured DNS provider APIs, custom webhooks, or RFC 2136 servers; a compromise here redirects or takes down hostnames.

  DNS 更新 — 针对所配置 DNS 服务商 API、自定义 webhook 或 RFC 2136 服务器的记录创建与更新；此处被攻破会劫持或下线主机名。
- **Network calls** — HTTPS/DNS requests to configured DNS providers, custom `url:` IP sources, and public IP echo services.

  网络请求 — 到所配置 DNS 服务商、自定义 `url:` IP 来源与公共 IP 回显服务的 HTTPS/DNS 请求。
- **Config file handling** — reading, writing, redacting on export, and in-memory migrating `config.json` (including legacy Cloudflare v1 configs).

  配置文件处理 — `config.json` 的读取、写入、导出脱敏及内存迁移（含旧版 Cloudflare v1 配置）。

## Out of scope / 不在范围内

- Vulnerabilities in upstream DNS providers, custom webhook targets, or public IP echo services (report upstream).

  上游 DNS 服务商、自定义 webhook 目标或公共 IP 回显服务的漏洞（向上游报告）。
- Issues requiring physical access to the host. / 需要物理访问主机的问题。
- Running dnsyn with over-scoped credentials on an untrusted host.

  在不受控主机上使用超出最小权限的凭据运行 dnsyn。

## Disclaimer / 免责声明

This software is provided "as is", without warranty of any kind.
Any commercial entity using this software is solely responsible for its own compliance with applicable laws and regulations, including the EU Cyber Resilience Act (CRA).

本软件按"原样"提供，不附带任何形式的担保。
任何使用本软件的商业实体，须自行负责遵守适用的法律法规，包括欧盟《网络弹性法案》（CRA）。
