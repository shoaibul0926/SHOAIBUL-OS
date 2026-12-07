# Playbook · Lead enrichment

Owner agent: `market-researcher`.

**Something comes in** — Shoaibul names a company/contact to prospect, or an Outbound CRM `Leads` row is added with `Stage = New`.

**Brain picks the job** — lead/account enrichment, not outreach.

**Reads what it knows** — checks the Outbound CRM (`Leads`/`Accounts` tabs, contract `DOCS/outbound-crm.md`) and Memory for any existing history on the company/contact before researching, so nothing gets re-researched or contradicted.

**Helpers do the work** — `market-researcher` looks up the company (industry, size, signals), the contact (name/title/public professional info), and writes a short ICP-fit rationale with sources noted. Tags `Account = Work` by default (ColabGlobal), or StepAhead if Shoaibul says the lead belongs there.

**Safety checks** — no invented facts (say "not found" rather than guess); only public, business-relevant info, nothing personal beyond what a B2B decision needs; never contacts anyone or drafts anything — that is `outbound-sdr`'s job, triggered only once `Stage` moves to `Researched`.

**Sign-off** — one line to Shoaibul: who, company, fit rationale, CRM row link. No further action until he or `outbound-sdr` picks it up.
