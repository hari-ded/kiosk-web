# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".

## Execution & Validation (Highest Priority)
1. **[2026-11-30] Pushing deploys the kiosk screen (Vercel)**
   Do instead: typecheck and `npm run build` first; ask before pushing; backend routes it calls must already be live.

## Domain Behavior Guardrails
1. **[2026-11-30] Live support calls were removed; support is tickets only**
   Do instead: don't bring back call/agent screens; `utils/printerTransport.ts` still needs socket.io-client.
2. **[2026-11-30] Out of station is decided by admins in the panel**
   Do instead: the kiosk only shows `OutOfStation` with the notice and reopening time from the backend.

## User Directives
1. **[2026-11-30] Ask before every push**
   Do instead: commit, then ask; commits come from the owner's account (hari-ded) with no Claude/Co-Authored-By attribution (global rule, 2026-12-01).
