# Playbook · CoS session logged to the tracker sheet

Owner agent: `cos-tracker`.

Trigger: a CoS setup/test-case session happens with an enablement contact (Mantra4Change, ShikshaLokam, etc.) — or an existing row's data/formatting needs fixing.

Flow:
1. Find the contact's row in the "AI Enablement || CoS" sheet (see `reference_ai_enablement_cos_sheet` memory for the link).
2. Fill CoS Setup Completed, Test Case Conducted, Outcome, Feedback — test case is only what was tested, feedback carries the setup/connection narrative.
3. Color the full row by status (legend 2026-12-01): light red `#F4CCCC` = just started, light orange `#FCE5CD` = aligned, dark orange `#E69138` = more enabled, light green `#D9EAD3` = fully enabled. Flag a mismatched row instead of silently recolouring.
4. Bold the key phrases in Test Case/Feedback via `textFormatRuns`, not markdown.
5. Set explicit row height if the wrapped text is long, and keep wrap/borders/alignment consistent with the rest of the sheet.
6. Log a one-line change note to `DATA/cos-tracker/<YYYY-MM-DD>.md`.

**Push handoff (2026-12-01)** — cos-tracker ends its report with `PUSH NEEDED: shoaibul-os + stepahead-sales-os`; the main session hands that to `github` to commit and push both.
