# Playbook · Outbound sequence

Owner agent: `outbound-sdr`.

**Something comes in** — an Outbound CRM lead reaches `Stage = Researched`/`Ready`, or Shoaibul asks to reach out to someone directly. Unlike `cold-inbound.md`, nobody wrote in first — this is the brain initiating contact.

**Brain picks the job** — outbound cold-email draft.

**Reads what it knows** — pulls the lead's enrichment from the Outbound CRM `Leads` tab and any existing thread history before drafting, so the first touch isn't generic.

**Helpers do the work** — `outbound-sdr` drafts step 1 (or the next step due) in Shoaibul's ColabGlobal account by default — StepAhead only if that's the connector live at the time or the lead is tagged StepAhead, never personal — succinct, specific, one clear ask, signed "Shoaibul," signature once.

**Safety checks** — draft-only, staged via `create_draft`/`update_draft` + `bin/gmail_draft.py` for any attachment; the Gatekeeper's Bash guard mechanically blocks any other send path (`smtplib`, raw Gmail API send calls, `mail -s`). No invented claims, pricing, or case studies. A reply, bounce, or unsubscribe on the thread stops that lead's sequence immediately.

**Sign-off** — draft link + which step + CRM row, for Shoaibul to review and send himself.
