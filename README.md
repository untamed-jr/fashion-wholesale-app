<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="Fashion Wholesale App" width="480">
  </picture>
</p>

<p align="center">
  <strong>An AI-powered operating system for fashion businesses.</strong><br>
  Wholesale and retail, run from one shared inventory.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-F59E0B?style=flat-square" alt="Status: in development">
  <img src="https://img.shields.io/badge/stage-workflow%20validation-6D4AFF?style=flat-square" alt="Stage: workflow validation">
  <img src="https://img.shields.io/badge/modes-wholesale%20%7C%20retail-17132B?style=flat-square" alt="Modes: wholesale and retail">
  <img src="https://img.shields.io/github/last-commit/untamed-jr/fashion-wholesale-app?style=flat-square" alt="Last commit">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#planned-modules">Modules</a> ·
  <a href="#one-shared-inventory">Inventory</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#license">License</a>
</p>

---

> [!IMPORTANT]
> This product is in early development. This repository does not contain a working application yet, and the features below describe what is planned.

## Overview

Fashion businesses often split their work across separate tools for buyers, orders, stock, stores and sales channels. This project aims to bring that work into one system for wholesalers, fashion brands, manufacturers and retailers, with a switch between **Wholesale** and **Retail** modes.

The goal is to reduce manual work and help businesses sell more.

## Planned modules

| Module | What it is meant to do |
| --- | --- |
| **Wholesale management** | AI buyer discovery and outreach, buyer CRM and follow-ups, shoppable digital catalogs, trade show order taking, and ordering with upfront, Net 30 and Net 60 terms |
| **Virtual showroom** | Private video appointments where reps present products and take orders, with AI notes and draft orders for approval. Meetings are recorded only with participant consent |
| **AI warehouse assistant** | Walk the warehouse with a phone and talk to the assistant to identify and photograph garments, scan barcodes, and record sizes, colors, quantities and locations |
| **Retail management** | Online store, customer CRM, AI-assisted marketing, retail orders, sales analytics and point-of-sale connections |
| **Live shopping** | Live selling events with real-time product features and order capture |
| **Centralized inventory** | A single stock record shared by every sales channel |

### Planned integrations

None of these are built yet. Each depends on what the platform allows.

| Area | Platforms |
| --- | --- |
| Wholesale marketplaces | Faire, JOOR, NuORDER |
| Point of sale | Square, Shopify POS, Clover, Lightspeed |
| Live shopping | TikTok Shop, Whatnot |

Product names are trademarks of their respective owners. Listing them here does not imply a partnership or endorsement.

## One shared inventory

Every channel is designed to read from and write to the same stock record.

```mermaid
flowchart LR
    A[Wholesale orders] --> I[(Shared inventory)]
    B[Trade shows] --> I
    C[Online store] --> I
    D[Retail point of sale] --> I
    E[Live shopping] --> I
    F[Warehouse assistant] --> I
```

## Roadmap

- [x] Interactive prototype
- [ ] Validate the core workflows
- [ ] Shared inventory and synchronization
- [ ] AI features
- [ ] Video appointments
- [ ] Payments
- [ ] Platform integrations

The order of the unchecked items is not final.

## Getting started

There is nothing to install or run yet. Setup instructions will be added with the first application code.

## License

No license has been chosen yet, so no permission to use, copy or distribute this work is granted beyond what GitHub's terms of service provide.
