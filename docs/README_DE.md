# 🇨🇭 NALA-Understory-RS (`v1.4.0-nala.6.6.6`) — Deutsche Dokumentation (Upstream Sync `#61`–`#63` + Wave-13: Roaring-Lite, Causal Merge, Offline HTML Atlas & Constant-Time `GF(256)` Shamir)

> **100% Native Safe Rust-Turbo (`Edition 2024`, Zero-Node.js, Zero-Python, `0` externe Crates, `0` `unsafe`, `0` Compiler-Warnungen, `~1.1 MB` Single Binary)**  
> **57 statische Prompt-Cache-sichere MCP-Tools · 60/60 Release Unit-Tests (`0.03 s`) · 9/9 Sicherheits-Invarianten · 59 gebenchmarkte Subsysteme · Verifiziert auf Apple Silicon M4 Max, Linux x86_64/arm64, Airgapped Proxmox VE (`unshare -n env -i`) & Windows 11**

## ⚛️ Upstream Sync (`#61`–`#63`, `#45`, `#50`) & Wave-13 Meilensteine (`RSI-UNDERSTORY-049..052`)
1. **Upstream Security & Bugfix Sync (`--provider-guard`, `#61/#62/#63/#45`):** Authentifizierte Model-Discovery (`/v1/models`) mit `(url, SHA-256(api_key))` Cache-Isolation & `"not-needed"`-Filter (`#63`), Fail-Closed `LLM_API_HEADERS` Sanitizer gegen CRLF/NUL/Smuggling (`#62`), strukturiertes `DreamMutationOutcome { ok, status, steps, max_steps }` (`#61`) sowie FIPS SHA-256 Constant-Time Profile-Auth (`#45`).
2. **`RSI-049` (`--phrase-search`) — Roaring-Lite Compressed Posting Lists & Positional Boolean Phrase Engine (`.okf.roar`):** **`323.4 ns/op`** (`1.86x` schneller als `< 600 ns` SLA) mit strikter `TenantZone`-Maskierung vor der Container-Intersection.
3. **`RSI-050` (`--branch-merge`) — Causal Event-Sourcing Ledger & 3-Way Semantic Branch Merge:** **`3.26 µs/op`** (`13.8x` schneller als `< 45 µs` SLA) mit SHA-256 Lamport-Kausalkette & strukturiertem Issue-`#61`-Outcome.
4. **`RSI-051` (`--export-atlas`) — Zero-CDN Offline Interactive OKF Knowledge Graph Single-File HTML Atlas:** **`70.16 µs/op`** (`21.4x` schneller als `< 1.5 ms` SLA) mit Mermaid-Support (`#50`), strenger CSP, vollständigem XSS-Escaping & automatischem `# [VAULT:*]` Strip.
5. **`RSI-052` (`--vault-split`) — Constant-Time Shamir Secret-Sharing (`k`-of-`n` über `GF(256)`):** **`2.55 µs/op`** (`7.06x` schneller als `< 18 µs` SLA), tabellenfrei gegen Cache-Timing-Angriffe inkl. SHA-256 Share- & Secret-Commitments.

## 🔐 Verifizierte `v1.4.0-nala.6.6.6` FIPS 180-4 `SHA-256` Hashes
- `macos-arm64`: `957eab7ced92385185911145c040e552c7fa1899d1d4d2c722c1a0c3eefbbbdb`
- `macos-x86_64`: `778c3eeb67d3f7b5db72c45c7bb0996c7d647a523272ffb9ec2e74ab843220b3`
- `linux-x86_64`: `6963ecd65d36b6817c305d01f6da7ebf38dc3d65e949f8a02a53db316ea0c027`
- `linux-aarch64`: `96eba244a36c8a79e4224cbd7c588e8aabbca1dfe932d93d672037970478c7ad`
- `windows-x86_64.exe`: `21937be66037396378908d9f6d9f49b4dd9628a365d03aab4677fc9fc28be1e6`
