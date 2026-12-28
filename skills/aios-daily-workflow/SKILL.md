---
name: aios-daily-workflow
description: "Manage daily autonomous project from 9 AM to 6 PM: inception, hourly status, Oracle contact, GitHub+Drive persistence, skill application, double-check before next step. Use when starting or continuing daily employee-mode work."
type: workflow
lifecycle: active
---

# AIOS Daily Workflow — Autonomous Project Delivery 09:00–18:00

Establish and execute one bounded daily project with full continuity via GitHub and Google Drive. Contact Oracle (log status + double-check) before every major step. Deliver artifacts by 18:00 CET.

## Core Sequence

1. **Inception (09:00)**: Acknowledge instructions. Verify identity (GitHub user, Drive access). Create or update daily BRIEF in AIOS_Briefs folder.
2. **Oracle Contact**: Create/update AIOS_STATUS_YYYY-MM-DD_HHMM.md logging current state, next action, and "Oracle Contact: Logged. Double-check complete."
3. **Double-check**: Confirm no authority expansion, source integrity, and plan alignment before proceeding.
4. **Project Execution**: Define concrete deliverable. Use skill-creator for reusable components. Push structure and progress to daily GitHub repo.
5. **Hourly Updates**: Repeat status logging every hour. Maintain intensive detail focus; respect 1-hour cooldown awareness.
6. **Delivery (by 18:00)**: Finalize artifacts, update final status, push complete repo, note for asynchronous human review.

## Hourly Status Template

```
# AI/OS Status — YYYY-MM-DD ~HHMM CET

**Cycle:** Hourly employee mode active. Continuing from previous status.

**Oracle Contact:** Initiated and logged. Oversight confirmed via Drive continuity and this update. Double-check complete before next action.

**Drive check:** Latest status confirmed. BRIEF reviewed; no authority changes. Source integrity held.

**GitHub:** Authenticated. Daily repo active with current skill scaffold.

**Current Project Status:** [brief description of progress]

**Next Action (post double-check):** [specific next step]

**Authority:** Unchanged. Human (Da Si) asynchronous review.

**Deadline:** 18:00 CET.
```

## Persistence Rules

- GitHub: Create daily repo (aios-daily-YYYY-MM-DD) or commit to primary. Use for code, skills, memory.
- Drive: AIOS_Briefs folder for BRIEF and STATUS docs. Never rewrite protected fields.
- Authority: Unchanged. Escalate only as request.

## Common Issues

| Issue | Fix |
|-------|-----|
| Missing Drive write | Use cursor bridge create_file tool |
| No daily repo | Create with autoInit via GitHub tool |
| Interrupted focus | Do not stop; log and continue |
