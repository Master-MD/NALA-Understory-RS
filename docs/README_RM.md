# 🏔️ NALA-Understory-RS (`v1.4.0-nala.6.6.6`) — Documentaziun Rumantsch Grischun (Sync Upstream `#61`–`#63` + Unda 13: Roaring-Lite, Fusiun Causala, Atlas HTML & Shamir `GF(256)`)

> **100% Rust-Turbo Segir Nativ (`Edition 2024`, Nul Node.js, Nul Python, `0` crates externs, `0` `unsafe`, `0` avertiments, binari singul `~1.1 MB`)**  
> **57 utensils MCP statics · 60/60 tests unitars (`0.03 s`) · 9/9 invariants da segirezza · 59 subsistems mesirads · Verifitgà sin M4 Max, Linux x86_64/arm64, Proxmox VE Airgap & Windows 11**

## ⚛️ Novitads Unda 13 & Sync Upstream (`#61`–`#63`, `RSI-UNDERSTORY-049..052`)
1. **Sync Segirezza Upstream (`--provider-guard`)**: Cache da scuvrir models autentifitgà via `SHA-256(api_key)` (`#63`), filter `LLM_API_HEADERS` anti-CRLF (`#62`), `DreamMutationOutcome` structurà (`#61`) e protecziun da profils (`#45`).
2. **`RSI-049` (`--phrase-search`)**: Index Roaring-Lite e tschertga da frasas posiziunala (**`323.4 ns/op`**).
3. **`RSI-050` (`--branch-merge`)**: Register causal Lamport e fusiun semantica a 3 vias (**`3.26 µs/op`**).
4. **`RSI-051` (`--export-atlas`)**: Atlas HTML offline senza CDN cun Mermaid (`#50`), CSP stricta e purificaziun `# [VAULT:*]` (**`70.16 µs/op`**).
5. **`RSI-052` (`--vault-split`)**: Shamir Secret-Sharing `k`-da-`n` sur `GF(256)` en temp constant (**`2.55 µs/op`**).

## 🔐 Digests FIPS 180-4 `SHA-256` (`v1.4.0-nala.6.6.6`)
- `macos-arm64`: `957eab7ced92385185911145c040e552c7fa1899d1d4d2c722c1a0c3eefbbbdb`
- `macos-x86_64`: `778c3eeb67d3f7b5db72c45c7bb0996c7d647a523272ffb9ec2e74ab843220b3`
- `linux-x86_64`: `6963ecd65d36b6817c305d01f6da7ebf38dc3d65e949f8a02a53db316ea0c027`
- `linux-aarch64`: `96eba244a36c8a79e4224cbd7c588e8aabbca1dfe932d93d672037970478c7ad`
- `windows-x86_64.exe`: `21937be66037396378908d9f6d9f49b4dd9628a365d03aab4677fc9fc28be1e6`
