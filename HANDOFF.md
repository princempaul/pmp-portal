# Handoff: pmp-portal

Update this at the end of every session. Keep it under one screen. Newest first. No patient
detail, no keys, no account ids (this repo is public).

## Where things stand

- Live at app.pmphealthcare.ca from `main` on GitHub Pages. No staging.
- Latest change on `main` (from git log): auth now verifies `token_hash` magic links inside the
  app and shows a clear notice for used or expired links.
- Before that: `CNAME` recreated, and the original files uploaded.
- `CLAUDE.md` and this file were added on branch `claude/dreamy-planck-9m88vg`. Not merged until
  Paul says so.

## Open items

The repo doesn't track these. The Launch board in Notion "PMP Operator" is the source of truth.

- `index.html` points to `DEPLOY.md` and `supabase/schema.sql`, but neither is in the repo. Decide
  whether to add them (schema only, no data, no keys) or remove the references.
- Not confirmed from the repo: whether the new magic-link flow was tested against a real inbox
  with a link scanner. Test before relying on it.

## Decisions to remember

- Demo mode (empty `supabaseUrl`) is the safe way to test. No real PHI in tests.
- Only the Supabase publishable key lives in the code. Nothing else secret, ever.
- `web-request` and `secure-message-*` are public functions called from other pages. Don't change
  their names or inputs without checking `pmphealthcare.ca` and `secure.html`.

## Handoff note for the next session

Format to follow when you finish:

```
Date:
What I changed (file and function, one line each):
Other projects this touches:
What I checked (demo mode, auth cases, links):
What I did not check:
Left half done / next step:
```
