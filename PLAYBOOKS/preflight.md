# Playbook · Preflight account check + write read-back

Owner: every agent that touches a Google connector (briefing, inbox, calendar-meetings, stepahead-pitch, docs-analyst, cos-tracker). Added 2026-11-27 after the 11-12 brief silently read Gmail=work but Calendar=personal and missed invites.

## 1. Preflight (first step of every dispatch, before any read or write)

Only one Google account can be connected per connector, and each connector can be on a different account. So before acting, find out which account each connector you will use is actually on:

- **Calendar:** `list_calendars` → the primary calendar's id is the connected account's address.
- **Gmail:** `search_threads` with query `in:sent`, 1 result → the From address is the connected account.
- **Sheets/Drive/Docs:** there is no "who am I" call. If a read of a known file fails with a permission error, treat it as a wrong-account signal.

Compare against the **expected account**: the one named in the dispatch prompt, or else the one that matches the thread's/meeting's company in the account map (`my-brain-architecture.md`).

- **All match:** carry on. Don't mention it.
- **Mismatch:** don't do the account-sensitive part (no drafts, accepts, or "nothing found" conclusions from the wrong account). Start the report with one line: `⚠️ ACCOUNT MISMATCH: Gmail=<x>, Calendar=<y>, expected <z>. Skipped: <what>.` Do the parts that are still valid, then stop. Never conclude "no events" or "no mail" from an account you weren't supposed to check.

Only check the connectors this dispatch actually uses. Run the checks in parallel with your first real read.

## 2. Read-back after every write

Connector writes can silently drop data (H23 emptied by a fill change on 11-25; `update_draft` wipes the signature and attachments).

- **Sheets:** `get_values` the row before writing. After writing, `get_values` the same row again and compare every cell you did *not* intend to change. If one changed or emptied, put the old value back once and say so in the report.
- **Gmail drafts:** after `create_draft`/`update_draft`, `get_draft` and check: signature present exactly once, grey with no underlined links (`PLAYBOOKS/signature.md`), attachments still there if there should be any, no quoted original text. `update_draft` never keeps the signature or attachments, so always re-supply both in the edit.
- **Calendar:** after `create_event`/`update_event`/`respond_to_event`, `get_event` and check time, attendees and response status.

One fix attempt only. If the read-back is still wrong, stop and report the exact cell/draft and what's off.
