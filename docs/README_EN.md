# 🇬🇧 NALA-Understory-RS (`v1.4.0-nala.6.6.6`) — English Documentation (Upstream Sync `#61`–`#63` + Wave-13: Roaring-Lite, Causal Merge, Offline HTML Atlas & Constant-Time `GF(256)` Shamir)

> **100% Native Safe Rust-Turbo (`Edition 2024`, Zero-Node.js, Zero-Python, `0` External Crates, `0` `unsafe`, `0` Compiler Warnings, `~1.1 MB` Single Binary)**  
> **57 Static Prompt-Cache-Safe MCP Tools · 60/60 Release Unit Tests (`0.03 s`) · 9/9 Runtime Security Invariants · 59 Benchmarked Subsystems · Verified on Apple Silicon M4 Max, Linux x86_64/arm64, Airgapped Proxmox VE (`unshare -n env -i`) & Windows 11**

## ⚛️ Upstream Sync (`#61`–`#63`, `#45`, `#50`) & Wave-13 Highlights (`RSI-UNDERSTORY-049..052`)
1. **Upstream Security & Bugfix Sync (`--provider-guard`, `#61/#62/#63/#45`):** Credential-scoped SHA-256 `/v1/models` discovery cache rejecting `"not-needed"` (`#63`), fail-closed `LLM_API_HEADERS` JSON sanitizer blocking CRLF/NUL/hop-by-hop headers (`#62`), structured `DreamMutationOutcome { ok, status, steps, max_steps }` (`#61`), and FIPS SHA-256 constant-time profile auth (`#45`).
2. **`RSI-049` (`--phrase-search`) — Roaring-Lite Compressed Posting Lists & Positional Boolean Phrase Engine (`.okf.roar`):** **`323.4 ns/op`** (`1.86x` faster than `< 600 ns` SLA) with strict `TenantZone` bitmasking prior to intersection.
3. **`RSI-050` (`--branch-merge`) — Causal Event-Sourcing Ledger & 3-Way Semantic Branch Merge:** **`3.26 µs/op`** (`13.8x` faster than `< 45 µs` SLA) with Lamport SHA-256 hash chain and structured Issue `#61` outcome.
4. **`RSI-051` (`--export-atlas`) — Zero-CDN Offline Interactive OKF Knowledge Graph Single-File HTML Atlas:** **`70.16 µs/op`** (`21.4x` faster than `< 1.5 ms` SLA) with Mermaid support (`#50`), strict CSP, XSS escaping & auto `# [VAULT:*]` strip.
5. **`RSI-052` (`--vault-split`) — Constant-Time Shamir Secret-Sharing (`k`-of-`n` over `GF(256)`):** **`2.55 µs/op`** (`7.06x` faster than `< 18 µs` SLA), table-free cache-timing resistant Galois arithmetic + FIPS SHA-256 share commitments.

## 🔐 Verified `v1.4.0-nala.6.6.6` FIPS 180-4 `SHA-256` Digests
- `macos-arm64`: `957eab7ced92385185911145c040e552c7fa1899d1d4d2c722c1a0c3eefbbbdb`
- `macos-x86_64`: `778c3eeb67d3f7b5db72c45c7bb0996c7d647a523272ffb9ec2e74ab843220b3`
- `linux-x86_64`: `6963ecd65d36b6817c305d01f6da7ebf38dc3d65e949f8a02a53db316ea0c027`
- `linux-aarch64`: `96eba244a36c8a79e4224cbd7c588e8aabbca1dfe932d93d672037970478c7ad`
- `windows-x86_64.exe`: `21937be66037396378908d9f6d9f49b4dd9628a365d03aab4677fc9fc28be1e6`
