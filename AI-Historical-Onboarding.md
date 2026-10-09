# Historical AI Onboarding Notes

> These are earlier agent-onboarding snapshots, preserved for history. They are not current product or architecture authority. Use [Architecture Overview](https://github.com/zuohaisu/wecom-archive/wiki/Architecture-Overview) and current code for implementation decisions.

## Historical AI Architecture Summary

> **Historical/secondary reference (reclassified by GitHub #92, 2026-08-28).**
> This former compact map predates the current tenant, billing, provider
> authorization, and worker architecture and incorrectly described some runtime
> details. Do not use it for implementation decisions.
>
> Read [Architecture Overview](https://github.com/zuohaisu/wecom-archive/wiki/Architecture-Overview)
> for the authoritative repository-backed map and
> [`docs/architecture/runtime-debt.md`](https://github.com/zuohaisu/wecom-archive/wiki/Runtime-Debt) before
> changing a compatibility path. The executable sources named there are the
> tie-breaker for module-level questions.

The former repository path is retired; this section preserves its historical context.

## Historical AI Onboarding Status Snapshot

> **Historical reference only (reclassified by GitHub #92, 2026-08-28).** This
> former point-in-time feature report contained pre-SaaS assumptions, including
> a single-tenant MVP and plaintext credential claims. It is not a current
> architecture or implementation source.
>
> Use [Architecture Overview](https://github.com/zuohaisu/wecom-archive/wiki/Architecture-Overview)
> for the current product, tenancy, WeCom, archive, billing, storage, and
> Platform Operations boundaries. Use the current GitHub Issues for active
> work; RND identifiers retained in older documents are migration provenance.

The former repository path is retired. Earlier implementation notes remain available through Git history, not as instructions for new work.

## Project Overview — Crowntime WeCom Archive

> **Status:** secondary AI-onboarding synopsis. The authoritative current map is
> [Architecture Overview](https://github.com/zuohaisu/wecom-archive/wiki/Architecture-Overview).

**Historical, pre-open-source description:** Proprietary hosted multi-tenant SaaS that archives,
decrypts, stores, and provides tenant-isolated WeCom conversation review.

## Project Goal

Provide a compliance and operational review tool for organizations using WeCom. The system automatically pulls conversation messages and media from the WeCom Conversation Archive API, decrypts them, and presents them in a searchable, timeline-based review console accessible to authorized administrators.

## Primary Capabilities

| Capability | Description |
|-----------|-------------|
| **Archive Sync** | Scheduled pull of encrypted messages from WeCom Archive API via C SDK |
| **Message Decryption** | RSA + AES decryption using WeCom's encryption scheme |
| **Media Download** | Scheduled download of image media from WeCom (with magic-byte validation) |
| **Conversation Review Console** | Three-column UI (staff/contact selector → conversation list → message timeline) |
| **Admin Auth** | WeCom OAuth employee login, with password fallback mode |
| **Tenant Management** | Multi-tenant tenant/identity, lifecycle, credential, and access model |
| **System Diagnostics** | Message reachability audit page (aggregate stats, no message content) |
| **i18n** | Chinese + English language switching in admin UI |

## Current State

**Codebase status:** core feature areas are implemented in this repository.
Live production state should be verified separately from repository contents.

New work is tracked in GitHub Issues. RND identifiers in history are migrated issue keys; they do not require Linear.

### What's Done

- Full archive sync + decryption pipeline (systemd-timed)
- Image media download pipeline (separate systemd timer)
- Conversation Review Console with all review modes
- WeCom OAuth login + password fallback
- Tenant-aware data model and session scoping
- Media storage abstraction layer (pluggable provider)
- Message reachability diagnostics

### What's In Progress / Planned

For current behavior, use the [Architecture Overview](https://github.com/zuohaisu/wecom-archive/wiki/Architecture-Overview) and current code.

---

*Migrated from the former `docs/ai/project-overview.md` snapshot.*
