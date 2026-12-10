<p align="center">
  <img src="./assets/banner.svg" alt="PrivateByte infrastructure-datasets banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-CC%20BY%204.0-111317?style=flat-square&labelColor=090a0b" alt="CC BY 4.0" />
  <img src="https://img.shields.io/badge/format-CSV%20%2B%20JSON-111317?style=flat-square&labelColor=090a0b" alt="CSV + JSON" />
  <a href="https://privatebyte.com/research"><img src="https://img.shields.io/badge/PrivateByte-Research-fafafa?style=flat-square&labelColor=090a0b" alt="PrivateByte Research" /></a>
</p>

# Open Infrastructure Datasets (CGNAT, Cloud VPS TCO, Proxy Expiry & 3-POP RTT)

[![3-POP Latency Verified](https://privatebyte.com/tools/badge/latency.svg)](https://privatebyte.com/tools/latency)
[![ASN Verified](https://privatebyte.com/tools/badge/asn.svg)](https://privatebyte.com/tools/asn)
[![CGNAT Checked](https://privatebyte.com/tools/badge/cgnat-checker.svg)](https://privatebyte.com/tools/cgnat-checker)

Open machine-readable infrastructure datasets (`CSV` & `JSON`, licensed under **CC BY 4.0**) maintained by **[PrivateByte Research](https://privatebyte.com/research)**.

---

## Included Datasets (`data/`)

| Dataset | CSV | JSON | Canonical Interactive Hub |
|---|---|---|---|
| **Global ISP CGNAT & Static IP Fee Index (`185` Carriers)** | [`isp-cgnat-index.csv`](./data/isp-cgnat-index.csv) | [`isp-cgnat-index.json`](./data/isp-cgnat-index.json) | [privatebyte.com/research/isp-cgnat-index](https://privatebyte.com/research/isp-cgnat-index) |
| **Cloud VPS All-In Price & Bandwidth Overages Index (`14` Clouds)** | [`cloud-vps-price-index.csv`](./data/cloud-vps-price-index.csv) | [`cloud-vps-price-index.json`](./data/cloud-vps-price-index.json) | [privatebyte.com/research/cloud-vps-price-index](https://privatebyte.com/research/cloud-vps-price-index) |
| **Proxy Bandwidth Expiry & ASN Reputation Benchmark (`8` Providers)** | [`proxy-asn-reputation-index.csv`](./data/proxy-asn-reputation-index.csv) | [`proxy-asn-reputation-index.json`](./data/proxy-asn-reputation-index.json) | [privatebyte.com/research/proxy-asn-reputation-index](https://privatebyte.com/research/proxy-asn-reputation-index) |
| **3-POP Exchange, AI API & Bot Latency Benchmark (`55` Endpoints)** | - | [`3pop-latency-benchmarks.json`](./data/3pop-latency-benchmarks.json) | [privatebyte.com/tools/latency](https://privatebyte.com/tools/latency) |
| **3-POP KVM VPS Network Throughput & Compute Benchmarks (`UK`, `NL`, `US`)** | [`yabs-3pop-benchmarks.csv`](./data/yabs-3pop-benchmarks.csv) | [`yabs-3pop-benchmarks.json`](./data/yabs-3pop-benchmarks.json) | [privatebyte.com/benchmarks](https://privatebyte.com/benchmarks) |

---

## Related Open-Source Tools & Directories

- **[Open Infrastructure Benchmarks Hub](https://privatebyte.com/benchmarks)** - Reproducible 3-POP throughput, 55-endpoint RTT, 14-cloud VPS TCO, 8-provider proxy expiry math, and post-quantum audits.
- **[Compare PrivateByte vs 18 Incumbents](https://privatebyte.com/compare)** - Side-by-side switch guides for Cloud VPS, Proxy, and Static IP/Tunnel providers.
- **[Technical Buyer Q&A Glossary (28 Answers)](https://privatebyte.com/glossary)** - Direct engineering answers on Crypto VPS, CGNAT/Static IP, Residential Proxies, and KVM VPS.
- **[pqc-audit Open-Source Post-Quantum CLI (MIT)](https://github.com/privatebyte-com/pqc-audit)** - 5-second read-only audit for OpenSSH ML-KEM, TLS 1.3 `X25519MLKEM768`, and WireGuard PSKs.

- **[PrivateByte WireGuard Gateway Docker Sidecar](https://github.com/privatebyte-com/gateway)** - Expose Plex, Jellyfin, Home Assistant, and game servers behind Starlink & 5G CGNAT via a [$3/mo Static IPv4 Gateway](https://privatebyte.com/gateway).
- **[PrivateByte Hosted Cloud MCP Server](https://github.com/privatebyte-com/mcp)** - Manage servers, snapshots, firewalls, and proxies from Claude, Cursor, or any MCP client (`https://mcp.privatebyte.com`).
- **[ASN Lookup & Carrier CGNAT Directory (520 Networks)](https://privatebyte.com/tools/asn)**
- **[14-Provider Interactive VPS Calculator (91 Head-to-Head Pairs)](https://privatebyte.com/tools/vps-price-calculator)**
- **[8-Provider Proxy Expiry & TCO Calculator (28 Head-to-Head Pairs)](https://privatebyte.com/tools/proxy-cost-calculator)**
- **[Full AI / LLM Markdown Manifest](https://privatebyte.com/llms-full.txt)**

## Attribution & License

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Underlying Autonomous System base records include IP data by [DB-IP](https://db-ip.com) (CC BY 4.0).
