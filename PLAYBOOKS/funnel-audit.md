# Playbook · Funnel audit

Owner agent: `revops-bi`.

**Something comes in** — Shoaibul asks how outbound/the funnel is doing, a periodic audit trigger, or `BI/data/` looks stale.

**Brain picks the job** — reporting/BI refresh, never a CRM write.

**Reads what it knows** — Outbound CRM (`Leads`/`Accounts`/`Sequences`/`Activity`, contract `DOCS/outbound-crm.md`) and the cos-tracker sheet if the ask spans both, read-only.

**Helpers do the work** — `revops-bi` computes stage counts, reply rate, stalled-lead flags, and refreshes `shoaibul-os/BI/data/*.csv` so the Power BI semantic model (`BI/OutboundCRM.SemanticModel`) has a current extract.

**Safety checks** — read-only against every live sheet; flags data problems and opt-outs rather than fixing CRM rows itself.

**Sign-off** — a few lines: headline funnel numbers + flags. Full detail lives in the refreshed CSVs/sheet, not the chat.
