# 🇮🇹 NALA-Understory-RS (`v1.4.0-nala.6.6.6`) — Documentazione Italiana (Sync Upstream `#61`–`#63` + Ondata 13: Roaring-Lite, Merge Causale, Atlante HTML & Shamir `GF(256)`)

> **100% Rust-Turbo Sicuro Nativo (`Edition 2024`, Zero Node.js, Zero Python, `0` crate esterni, `0` `unsafe`, `0` warning, binario singolo `~1.1 MB`)**  
> **57 strumenti MCP statici · 60/60 test unitari (`0.03 s`) · 9/9 invarianti di sicurezza · 59 sottosistemi misurati · Verificato su M4 Max, Linux x86_64/arm64, Proxmox VE Airgap & Windows 11**

## ⚛️ Novità Ondata 13 & Sync Upstream (`#61`–`#63`, `RSI-UNDERSTORY-049..052`)
1. **Sync Sicurezza Upstream (`--provider-guard`)**: Scoperta modelli autenticata isolata via `SHA-256(api_key)` (`#63`), filtro `LLM_API_HEADERS` anti-CRLF/smuggling (`#62`), `DreamMutationOutcome` tipizzato (`#61`) e autenticazione profili a tempo costante (`#45`).
2. **`RSI-049` (`--phrase-search`)**: Indice Roaring-Lite e ricerca booleana posizionale (**`323.4 ns/op`**, maschera `TenantZone`).
3. **`RSI-050` (`--branch-merge`)**: Registro causale Lamport e merge semantico a 3 vie (**`3.26 µs/op`**).
4. **`RSI-051` (`--export-atlas`)**: Atlante HTML offline Zero-CDN con Mermaid (`#50`), CSP rigorosa e rimozione `# [VAULT:*]` (**`70.16 µs/op`**).
5. **`RSI-052` (`--vault-split`)**: Shamir Secret Sharing `k`-di-`n` su `GF(256)` a tempo costante senza tabelle (**`2.55 µs/op`**).

## 🔐 Digest FIPS 180-4 `SHA-256` (`v1.4.0-nala.6.6.6`)
- `macos-arm64`: `957eab7ced92385185911145c040e552c7fa1899d1d4d2c722c1a0c3eefbbbdb`
- `macos-x86_64`: `778c3eeb67d3f7b5db72c45c7bb0996c7d647a523272ffb9ec2e74ab843220b3`
- `linux-x86_64`: `6963ecd65d36b6817c305d01f6da7ebf38dc3d65e949f8a02a53db316ea0c027`
- `linux-aarch64`: `96eba244a36c8a79e4224cbd7c588e8aabbca1dfe932d93d672037970478c7ad`
- `windows-x86_64.exe`: `21937be66037396378908d9f6d9f49b4dd9628a365d03aab4677fc9fc28be1e6`
