# UNERASED.ART — Archival Schemas & Custody Standards

Open metadata schemas, provenance data structures, and offline custody protocols for **[UNERASED.ART](https://unerased.art)** — a non-profit digital heritage preservation and provenance infrastructure for endangered and looted Ukrainian museum collections.

## Core Principles

- **CIDOC-CRM v7.1 Alignment:** Archival records follow international museum documentation standards so records remain interoperable with institutions, researchers, and cultural registries.
- **Offline Master Custody:** High-resolution archival master scans (TIFF) never leave custodian control and are never uploaded to public web servers. Integrity is verified cryptographically via `SHA-256` digests.
- **Confidential ("Empty Wall") Mode:** Museums under occupation or active security risk can register inventory provenance and cryptographic fingerprints without publishing artwork imagery.
- **Non-Commercial Provenance Anchoring:** Planned on-chain records (Arweave + Solana) serve strictly as permanent, non-commercial timestamps and patronage receipts — never speculative NFTs.

## Repository Structure

| Path | Description |
| :--- | :--- |
| `schemas/cidoc-crm-artwork.schema.json` | JSON Schema (Draft 2020-12) for museum artwork provenance records aligned with CIDOC-CRM v7.1. |
| `schemas/patron-receipt.schema.json` | JSON Schema for non-transferable, non-commercial patronage receipts (`NON_COMMERCIAL_PATRON_RECEIPT`). |
| `examples/nk-zh37.json` | Illustrative artwork record based on Nova Kakhovka Art Gallery inventory (`Ж-37` / `КН 4401`). |
| `docs/OFFLINE-CUSTODY.md` | Protocol specification for offline master storage, hashing, and privacy modes. |
| `LICENSE` | MIT License. |

## Project Status & Roadmap

- **v1 (Current):** Public archival showcase (`unerased.art`), open metadata schemas (this repository), and closed AI brushwork-screening research prototype (`ai.unerased.art`).
- **v2 (Planned):** Local museum ingestion CLI (Word/Excel + offline TIFF hashing), PostgreSQL + `pgvector` registry backend, Arweave permanent JSON storage, and Solana integrity anchoring.

## Contact

- Website: [https://unerased.art](https://unerased.art)
- Email: `hello@unerased.art`
