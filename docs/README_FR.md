# 🇫🇷 NALA-Understory-RS (`v1.4.0-nala.6.6.6`) — Documentation Française (Sync Upstream `#61`–`#63` + Vague 13 : Roaring-Lite, Fusion Causale, Atlas HTML & Shamir `GF(256)`)

> **100% Rust-Turbo Sûr Natif (`Edition 2024`, Zéro Node.js, Zéro Python, `0` crate externe, `0` `unsafe`, `0` avertissement, binaire unique `~1.1 MB`)**  
> **57 outils MCP statiques · 60/60 tests unitaires (`0.03 s`) · 9/9 invariants de sécurité · 59 sous-systèmes mesurés · Vérifié sur M4 Max, Linux x86_64/arm64, Proxmox VE Airgap & Windows 11**

## ⚛️ Nouveautés Vague 13 & Sync Upstream (`#61`–`#63`, `RSI-UNDERSTORY-049..052`)
1. **Sync Sécurité Upstream (`--provider-guard`)** : Découverte de modèles authentifiée isolée par `SHA-256(api_key)` (`#63`), assainisseur `LLM_API_HEADERS` anti-CRLF/smuggling (`#62`), résultat typé `DreamMutationOutcome` (`#61`) et authentification de profil temps constant (`#45`).
2. **`RSI-049` (`--phrase-search`)** : Index Roaring-Lite & recherche booléenne positionnelle (**`323.4 ns/op`**, masquage strict `TenantZone`).
3. **`RSI-050` (`--branch-merge`)** : Journal causal Lamport & fusion sémantique 3-voies (**`3.26 µs/op`**, chaîne SHA-256).
4. **`RSI-051` (`--export-atlas`)** : Atlas HTML interactif hors-ligne Zero-CDN avec Mermaid (`#50`), CSP stricte & purge `# [VAULT:*]` (**`70.16 µs/op`**).
5. **`RSI-052` (`--vault-split`)** : Partage de secret Shamir `k`-sur-`n` sur `GF(256)` temps constant sans table (**`2.55 µs/op`**).

## 🔐 Empreintes FIPS 180-4 `SHA-256` (`v1.4.0-nala.6.6.6`)
- `macos-arm64`: `957eab7ced92385185911145c040e552c7fa1899d1d4d2c722c1a0c3eefbbbdb`
- `macos-x86_64`: `778c3eeb67d3f7b5db72c45c7bb0996c7d647a523272ffb9ec2e74ab843220b3`
- `linux-x86_64`: `6963ecd65d36b6817c305d01f6da7ebf38dc3d65e949f8a02a53db316ea0c027`
- `linux-aarch64`: `96eba244a36c8a79e4224cbd7c588e8aabbca1dfe932d93d672037970478c7ad`
- `windows-x86_64.exe`: `21937be66037396378908d9f6d9f49b4dd9628a365d03aab4677fc9fc28be1e6`
