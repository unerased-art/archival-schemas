# Offline Master Custody Protocol (v1)

## Purpose

Cultural institutions often hesitate to share archival master scans online due to security concerns, institutional copyright policies, and the risk of unauthorized reproduction. UNERASED.ART separates **cryptographic provenance proof** from **raw master file hosting**.

## Core Rules

1. **Zero Server Exposure for Masters:** Archival high-resolution scans (`.tif` / `.tiff`) remain strictly on offline storage controlled by the museum or authorized custodian. They are never uploaded to web servers, public cloud buckets, or blockchains.
2. **Local Cryptographic Fingerprinting:** A local, open-source ingestion utility reads the custodian's offline folder and computes deterministic `SHA-256` digests for:
   - Each individual master scan (`sha256_master`).
   - The official museum inventory document (`source_inventory_sha256`).
3. **Lightweight Derivatives Only:** For collections approved for `public` visibility, the local tool generates compressed web previews (WebP/JPEG). For `confidential` collections, no image derivatives leave the custodian's machine — the registry displays structured metadata and integrity hashes only ("Empty Wall" mode).
4. **Independent Verification:** Years later, if an artwork resurfaces or provenance is disputed, the custodian can re-hash the offline master file and mathematically prove it matches the timestamped `SHA-256` record anchored on Arweave and Solana.
