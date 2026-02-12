# Sentinel Bootstrap

This repository contains the hardening scripts, configurations, and identity directives for the **Sentinel Integrations** platform.

## Architecture
- **Base:** [ovh/debian-cis](https://github.com/ovh/debian-cis) (PCI-DSS compliant hardening)
- **Overlay:** NIST/FIPS-specific hardening and identity directives
- **Target:** NUC 13 Pro (Sentinel-Alpha)

## Directory Structure
- `vendor/`: Third-party hardening tools
- `overlay/`: Sentinel-specific security and config overlays
- `scripts/`: Bootstrap and maintenance automation
- `knowledge/`: Directives for the Sentinel Agent (IDENTITY.md, SOUL.md)
- `docs/`: Audits and design documents
