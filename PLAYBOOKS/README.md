# Playbooks

**Same playbooks, both accounts (2026-12-01):** every playbook here runs the same way for the work account (shoaibul@colabglobal.org) and the StepAhead account (shoaibul@stepaheadco.com). Only the account changes: drafts, meetings and logs happen in the account that owns the thread or client, and data never crosses between them (`CLIENTS/README.md` cross-account wall). No playbook is work-only or StepAhead-only unless its name says so (`stepahead-thankyou`).

Recurring workflows — each describes one end-to-end use case and names the agent that owns it.

| Playbook | Owner |
|---|---|
| [daily-brief.md](daily-brief.md) | `briefing` agent |
| [cold-inbound.md](cold-inbound.md) | `inbox` agent (+ `docs-analyst` if a doc is attached) |
| [meeting-lifecycle.md](meeting-lifecycle.md) | `calendar-meetings` agent |
| [stepahead-thankyou.md](stepahead-thankyou.md) | `stepahead-pitch` agent |
| [cos-tracker-update.md](cos-tracker-update.md) | `cos-tracker` agent |
| [client-architecture-request.md](client-architecture-request.md) | `enablement-architect` agent |
| [known-opens.md](known-opens.md) | Main session directly — no agent dispatch |
| [mode-switch.md](mode-switch.md) | Main session directly — account-context change, not a task |
| [preflight.md](preflight.md) | Every agent using a Google connector (account check + read-back) |
| [signature.md](signature.md) | Every drafting agent (grey, no-underline signature) |
| [cos-setup-security.md](cos-setup-security.md) | Shoaibul, in every CoS setup/catch-up session (pre-setup scan, shared-login rules, alert response) |
| [lead-enrichment.md](lead-enrichment.md) | `market-researcher` agent |
| [outbound-sequence.md](outbound-sequence.md) | `outbound-sdr` agent |
| [funnel-audit.md](funnel-audit.md) | `revops-bi` agent |

See `MAPS/playbook-agent-map.md` for the full playbook ↔ agent ↔ data ↔ hook wiring.
