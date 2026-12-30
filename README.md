# 🌱🦀 NALA-Understory-RS (`v1.4.0-nala.6.6.6`) — Production 100% Safe Rust Engine for `thecodacus/understory` (Full Upstream Sync `#61`–`#63` + Wave-13 Roaring-Lite, Causal Merge, Offline HTML Atlas & Constant-Time `GF(256)` Shamir)

> **Wave-13 (`v1.4.0`) Drop-in 100% Native Safe Rust-Turbo (`Edition 2024`, Zero-Node.js, Zero-Python, `0` External Crates, `0` `unsafe`, `0` Compiler Warnings, `~1.1 MB` Single Binary, 100% Universal Standalone) Rewrite & 13-Wave Evolution (`RSI-UNDERSTORY-001..052`) of [`thecodacus/understory`](https://github.com/thecodacus/understory)**  
> **57 Static Prompt-Cache-Safe MCP Tools · 60/60 Release Unit Tests (`0.03 s`) · 59 Benchmarked Subsystems · 9/9 Runtime Security Invariants · Full Upstream Parity (`#18`, `#23`, `#33`, `#34`, `#40`, `#45`, `#47`, `#49`, `#50`, `#51`–`#63`) · Verified on Apple Silicon M4 Max, Linux x86_64/arm64, Airgapped Proxmox VE (`unshare -n env -i`) & Windows 11!**  
> **Multi-Language Documentation Hub:** 🇨🇭 [Deutsch (`docs/README_DE.md`)](docs/README_DE.md) · 🇫🇷 [Français (`docs/README_FR.md`)](docs/README_FR.md) · 🇮🇹 [Italiano (`docs/README_IT.md`)](docs/README_IT.md) · 🏔️ [Rumantsch Grischun (`docs/README_RM.md`)](docs/README_RM.md) · 🇬🇧 [English (`docs/README_EN.md`)](docs/README_EN.md)  
> **Beginner & Caveman Guides:** 🪨 [`CAVEMAN_GUIDE.md`](CAVEMAN_GUIDE.md) · ❓ [`FAQ.md`](FAQ.md) · ⚖️ [`LICENSE`](LICENSE) (`Apache-2.0`) & [`LICENSE_SUMMARY_5LANG.md`](LICENSE_SUMMARY_5LANG.md) · 📜 [`README_UPSTREAM_UNDERSTORY.md`](README_UPSTREAM_UNDERSTORY.md)

---

## ⚛️ Wave-13 & Upstream Sync Highlights (`v1.4.0-nala.6.6.6` · `RSI-UNDERSTORY-049..052` + Upstream `#61/#62/#63/#45/#50`)

| Module | Capability (`100%` Native Safe Rust · `0` External Crates · `0` `unsafe` · `0` Warnings) | Measured Latency (M4 Max) | Security / Invariant |
| :--- | :--- | ---: | :--- |
| **`Upstream #61/#62/#63` (`--provider-guard`)** | **Full Upstream Security & Bugfix Parity:** Authenticated `/v1/models` discovery cache scoped by `(url, SHA-256(api_key))` rejecting `"not-needed"` (`#63`), fail-closed `LLM_API_HEADERS` JSON sanitizer (`#62`), structured `DreamMutationOutcome { ok, status, steps, max_steps }` (`#61`) & SHA-256 constant-time profile auth (`#45`). | **`12.99 µs`** (`9/9` Self-Audit) | Blocks CRLF/NUL header injection, hop-by-hop smuggling (`Host`/`Transfer-Encoding`), cross-credential cache leaks & timing side-channels (`INV-08`). |
| **`RSI-049` (`--phrase-search`)** | **Roaring-Lite Compressed Posting Lists & Positional Boolean Phrase Engine (`.okf.roar`):** Hybrid 16-bit Array/Bitmap containers with exact `"phrase" AND term NOT exclude` positional matching. | **`323.4 ns/op`** (`1.86x` SLA) | Strict `TenantZone` bitmasking before container intersection (`0` cross-zone leakage). |
| **`RSI-050` (`--branch-merge`)** | **Deterministic Stateful Causal Event-Sourcing Ledger & 3-Way Semantic Branch Merge:** Git-free Lamport-clock SHA-256 hash-chained section merging across parallel agent branches + Issue `#61` typed outcome. | **`3.26 µs/op`** (`13.8x` SLA) | Tamper-evident causal hash chain + monotonic Lamport clock + structured `ok/status/steps`. |
| **`RSI-051` (`--export-atlas`)** | **Zero-CDN Offline Interactive OKF Knowledge Graph Single-File HTML Atlas Exporter:** Autarkic offline HTML5 graph explorer with PageRank node sizing, live filter & Mermaid diagram blocks (`#50`). | **`70.16 µs/op`** (`21.4x` SLA) | Strict `Content-Security-Policy` (`default-src 'none'`), full XSS HTML-escaping & auto `# [VAULT:*]` strip. |
| **`RSI-052` (`--vault-split`)** | **Constant-Time Shamir Secret-Sharing (`k`-of-`n` over `GF(256)`) Airgap Key Recovery:** Splits & reconstructs 256-bit Bundle-Sealing / XMSS-Lite seeds via table-free Russian-Peasant Galois arithmetic. | **`2.55 µs/op`** (`7.06x` SLA) | Zero branches, zero S-box lookup tables (cache-timing immune) + FIPS SHA-256 share & secret commitments (`INV-09`). |

---

## 🌍 5-Language Executive Overview (`v1.4.0-nala.6.6.6` · `57` MCP Tools · `60/60` Unit Tests)

| Language | Summary |
| :--- | :--- |
| 🇨🇭 **Deutsch (DE)** | **NALA-Understory-RS (`v1.4.0-nala.6.6.6`)** ist die 100% native Safe-Rust Engine (`Edition 2024`, `0` Crates, `0` `unsafe`, `0` Warnings) mit vollständigem Upstream-Sync (`#61`–`#63`, `#45`, `#50`), Roaring-Lite Phrasen-Engine (`323.4 ns`), Causal 3-Wege Branch-Merge (`3.26 µs`), Zero-CDN Offline HTML-Atlas (`70.16 µs`), Constant-Time `GF(256)` Shamir Secret-Sharing (`2.55 µs`), `9/9` Self-Audit-Invarianten und `57` statischen MCP-Tools (`60/60` Tests, `59` Subsysteme). |
| 🇫🇷 **Français (FR)** | **NALA-Understory-RS (`v1.4.0-nala.6.6.6`)** est le moteur 100% Rust sûr (`Edition 2024`, `0` crate externe, `0` avertissement) avec synchronisation upstream complète (`#61`–`#63`), recherche booléenne Roaring-Lite (`323.4 ns`), fusion causale 3-voies (`3.26 µs`), Atlas HTML hors-ligne sans CDN (`70.16 µs`) et partage de secret Shamir `GF(256)` temps constant (`2.55 µs`, `57` outils MCP, `60/60` tests). |
| 🇮🇹 **Italiano (IT)** | **NALA-Understory-RS (`v1.4.0-nala.6.6.6`)** è il motore 100% Rust sicuro (`Edition 2024`, `0` dipendenze, `0` warning) con sincronizzazione upstream completa (`#61`–`#63`), motore posizionale Roaring-Lite (`323.4 ns`), merge causale a 3 vie (`3.26 µs`), Atlante HTML offline Zero-CDN (`70.16 µs`) e Shamir Secret Sharing `GF(256)` a tempo costante (`2.55 µs`, `57` strumenti MCP, `60/60` test). |
| 🏔️ **Rumantsch (RM)** | **NALA-Understory-RS (`v1.4.0-nala.6.6.6`)** è il motor 100% Rust segir (`Edition 2024`, `0` crates) cun sincronisaziun upstream cumpletta (`#61`–`#63`), tschertga da frasas Roaring-Lite (`323.4 ns`), fusiun causala a 3 vias (`3.26 µs`), Atlas HTML offline senza CDN (`70.16 µs`) e Shamir Secret Sharing `GF(256)` (`2.55 µs`, `57` utensils MCP, `60/60` tests). |
| 🇬🇧 **English (EN)** | **NALA-Understory-RS (`v1.4.0-nala.6.6.6`)** is a 100% native safe Rust-Turbo (`Edition 2024`, zero crates, zero `unsafe`, zero warnings) drop-in engine for `thecodacus/understory` & `OKF v0.1` delivering full upstream `#61`–`#63` security/bugfix sync, `RSI-001..052`, `57` prompt-cache-safe MCP tools, `60/60` unit tests, `9/9` self-audit invariants, and `59` benchmarked subsystems. |

---

## ⚡ Self-Tested 59-Subsystem Benchmark Across 3 Hardware Classes (incl. Airgapped Proxmox VE)

Tested on the official OKF v0.1 `sample-bundle` (`10,000` iterations via `nala-understory-rs --bench`):

| Subsystem / Operation | Upstream (`Node.js 22`) | Apple Silicon M4 Max (`arm64`) | Dual Xeon Server (`Linux x86_64`) | Proxmox VE Airgapped (`unshare -n env -i`) | Peak Speedup / SLA |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **1–55. Core OKF + `RSI-001..048` (Waves 1–12)** | `48 µs – 3.84 ms` | **`17.5 ns` – `195.9 µs`** | `49.7 ns` – `433.2 µs` | `61.3 ns` – `507.9 µs` | **All 55 SLAs beaten** |
| **56. `RSI-049` Roaring-Lite Phrase Boolean** | *External Engine* | **`323.4 ns`** | `1,479.4 ns` | `1,759.3 ns` | **1.86x beat `<600 ns` SLA** |
| **57. `RSI-050` Causal 3-Way Merge + `#61`** | *String-Match* | **`3.26 µs`** | `11.40 µs` | `13.42 µs` | **13.8x beat `<45 µs` SLA** |
| **58. `RSI-051` Zero-CDN Offline HTML Atlas `#50`** | *React + CDN* | **`70.16 µs`** | `99.83 µs` | `114.82 µs` | **21.4x beat `<1.5 ms` SLA** |
| **59. `RSI-052` Shamir `GF(256)` `k`-of-`n` Split** | *N/A* | **`2.55 µs`** | `6.31 µs` | `7.91 µs` | **7.06x beat `<18 µs` SLA** |

---

## 🔐 Cryptographic FIPS 180-4 `SHA-256` Binary Manifest (`v1.4.0-nala.6.6.6`)

| Platform / Architecture | Binary Asset | HAL Profile | FIPS 180-4 `SHA-256` Digest |
| :--- | :--- | :--- | :--- |
| **macOS Apple Silicon (`arm64`)** | `nala-understory-rs-macos-arm64` | `APPLE_SILICON_ARM64_NEON` | `957eab7ced92385185911145c040e552c7fa1899d1d4d2c722c1a0c3eefbbbdb` |
| **macOS Intel (`x86_64`)** | `nala-understory-rs-macos-x86_64` | `MACOS_INTEL_X86_64_SSE42_AVX` | `778c3eeb67d3f7b5db72c45c7bb0996c7d647a523272ffb9ec2e74ab843220b3` |
| **Linux Static PIE (`x86_64`, Musl)** | `nala-understory-rs-linux-x86_64` | `LINUX_X86_64_UNIVERSAL` | `6963ecd65d36b6817c305d01f6da7ebf38dc3d65e949f8a02a53db316ea0c027` |
| **Linux Static (`aarch64`, Musl)** | `nala-understory-rs-linux-aarch64` | `LINUX_ARM64_NEON_UNIVERSAL` | `96eba244a36c8a79e4224cbd7c588e8aabbca1dfe932d93d672037970478c7ad` |
| **Windows 10/11 (`x86_64` PE32+)** | `nala-understory-rs-windows-x86_64.exe` | `WINDOWS_X86_64_UNIVERSAL` | `21937be66037396378908d9f6d9f49b4dd9628a365d03aab4677fc9fc28be1e6` |

---

## 🚀 Quickstart (Drop-In MCP Server & CLI for macOS, Linux, Proxmox & Windows)

### 1. One-Liner Install with Automatic `SHA-256` Verification
```bash
# macOS & Linux
curl -fsSL https://raw.githubusercontent.com/Master-MD/NALA-Understory-RS/main/install.sh | sh

# Windows PowerShell
irm https://raw.githubusercontent.com/Master-MD/NALA-Understory-RS/main/install.ps1 | iex
```

### 2. CLI Commands (`v1.4.0-nala.6.6.6` — 57 MCP Tools, 9/9 Invariants & 59 Benchmarked Subsystems)
```bash
nala-understory-rs --standalone-check
nala-understory-rs --bench
nala-understory-rs --phrase-search "customer record"
nala-understory-rs --branch-merge
nala-understory-rs --export-atlas okf_atlas.html
nala-understory-rs --vault-split
nala-understory-rs --provider-guard
nala-understory-rs --self-audit --strict
nala-understory-rs --mcp-stdio --bundle /path/to/okf-bundle
```
