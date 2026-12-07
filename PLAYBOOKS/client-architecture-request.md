# Playbook · Client requests their own CoS architecture

Owner agent: `enablement-architect`.

Trigger: after a client's enablement session, the contact (Mantra4Change, ShikshaLokam, Indic-EMS, or other) tells Shoaibul what agents/integrations they want connected to their own CoS. Shoaibul relays what they said to the main session.

Flow:
1. Capture the contact's own stated priorities and ideas — not a template copy of another contact's architecture, even within the same org.
2. Dispatch `enablement-architect` to draft a proposal sized to CLAUDE.md §15 (only the sections that matter): objective, proposed modules, integrations, security/permissions, essential-now vs. later.
3. Save the proposal to `CLIENTS/<Org>/<person-name>-architecture.md` with **Status: Proposed**.
4. Log the run to `DATA/enablement-architect/<YYYY-MM-DD>.md`.
5. Present the proposal to Shoaibul. Nothing gets built until he reviews and approves it — the Proposed-status file is the required checkpoint before any implementation step.
6. Once approved, building the actual agent(s) for the client is a separate, explicit task — not automatic from this playbook.
