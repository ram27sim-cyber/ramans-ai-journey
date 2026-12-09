# Claude Workspace Index

As of 2026-12-09 · Ramandeep Singh

This is the single map of every active Claude-related project: what it is, where its files actually live (if anywhere), and current status in one line. Each project's own CLAUDE.md or memory file holds the full detail — this page is for finding things, not for storing them twice.

## Projects

| Project | Where it lives | Status |
| --- | --- | --- |
| Decoding the ICU (ebook) | Local: Claude Projects/icu-family-ebook/ (separate copy on each machine, no sync) | Manuscript + cover done; next: publish to Amazon KDP |
| Clinic AI service | Local: Claude Projects/clinic-ai-service/ (separate copy on each machine, no sync) | Pre-build; no working demo yet |
| YouTube channel | Local: Claude Projects/youtube-channel/ (separate copy on each machine, no sync) | Planning; audience angle (investor vs. patient) undecided |
| Gardening app | Local: Claude Projects/gardening-app/ (built in Lovable; separate copy on each machine, no sync) | In build — class project |
| Wardrobe organiser app | Local: Claude Projects/wardrobe-organiser-app/ (Lovable + Replit; separate copy on each machine, no sync) | In build; on-device-vs-cloud storage conflict unresolved |
| Reading summarizer workflow | Local: Claude Projects/reading-summarizer-workflow/ (separate copy on each machine, no sync) | Prompt tested on 5 links; scaling to full automation |
| ramans-ai-journey (this GitHub repo) | Cloned on both machines: Mac ~/Documents/ramans-ai-journey (added 2026-12-09), Windows C:\Users\Raman\Documents\ramans-ai-journey (no sync; use git) | Active repo; contains nurse-shift-scheduler tool (built, HTML app) — README's Tools section not yet updated to list it |
| Daily Breakfast Planner | Claude.ai artifact ([link](https://claude.ai/artifact/EVu2ovgWRfHRFXvfGgYh5Q)); source files on Mac only: ~/Documents/Claude Projects/breakfast-planner/ (not in git; the live artifact is the source of truth) | Live. High-protein low-carb menu for two, no mushrooms (allergy); weekly cloud task refreshes recipes and adds calendar reminders every Saturday 8 pm Dubai; voice input and read-aloud added 2026-12-09 |
| Riley (Vapi voice agent) | Hosted (Vapi + Val Town); no local folder | Working; "send texts" feature still pending |
| Jarvis (desktop voice assistant) | Decommissioned 2026-10-08 | No files remain anywhere |
| voice-agent-mvp (3rd voice agent) | Local: Claude Projects/voice-agent-mvp/ (separate copy on each machine, no sync; canonical copy since 2026-10-14 migration) | MVP working; Phase 2 Tier 0 live. Old Windows-only backup at Documents\Claude Work\voice-agent-mvp\ not yet deleted — still has a live .env API key |
| Dropbox cleanup | Windows: D:\Dropbox, D:\DropboxBackup | Resolved; Dropbox Plus active; 2012–13 videos still single point of failure. Dropbox no longer holds Claude Projects (removed 2026-11-06); verified backup of everything lives in D:\DropboxBackup |
| Perioperative Risk & Drug Console | Claude.ai artifact only, no device file ([link](https://claude.ai/artifact/Bfnw3WAemtmNgfbEMJ2obV)) | Self-tested only, not used on real patients |
| OT conversion tracker | Local: Claude Projects/ot-conversion-tracker/ | Stage 1; pipeline not yet validated with real hospital data |
| n8n automations (Google Sheets) | Not yet set up | Planning stage |
| Bill reminders | Google Calendar | Active: ADCB, DIB card + DIB EMI reminders |

## Known gaps

- Resolved 2026-10-23: the n8n memory duplicate was merged, and all six Mac-only project folders were migrated into Dropbox `Claude Projects/`. Dropbox is now the single standard location for every project, on every machine; Google Drive stays connected for Gmail/Calendar only, not file storage.
- Resolved 2026-10-24: the `voice-agent-mvp` "duplicate" was not actually a conflict — it was a documented 2026-10-14 migration to Dropbox that this index hadn't caught up on. Both machines' local CLAUDE.md files now record this.
- Resolved 2026-10-24: `mood-tracker` and `testing claude\dad-75.html` were mock-drill test files, confirmed by Ramandeep and deleted — not real projects, removed from this index.
- Resolved 2026-10-25: corrected the ramans-ai-journey status line above — the repo's README does not actually list nurse-shift-scheduler (its Tools section is still empty); the tool itself is real and present in the repo at `nurse-shift-scheduler/index.html`.
- Flagged 2026-10-25: an older memory note ("hospital_ai_dosing_tool", 2026-09-19, filed under a separate Claude.ai Project) describes a pitch for an AI dosing/crisis-management tool for ICU, Emergency and anaesthesia at Ramandeep's own hospital. Unclear whether this is the same idea as the tracked "Clinic AI service" row above or a separate, untracked item — Ramandeep to say which.
- Resolved 2026-11-06: Claude Projects moved out of Dropbox to a local folder on each machine (652 files verified by checksum). The two copies do not sync, so changes on one machine must be copied across by hand. Rows above updated 2026-12-09 to say so.
- Added 2026-12-09: Daily Breakfast Planner row; ramans-ai-journey is now also cloned on the Mac.
- Not re-checked 2026-12-09: the Windows laptop's own notes, the voice-agent-mvp .env backup flag, and the hospital_ai_dosing_tool question above.
- This index is a snapshot as of 2026-12-09. It will go stale unless updated whenever a project's status changes materially — treat it as a map to re-check, not a live feed.

## Companion copy

A live, editable version of this same index also exists as a Claude Doc: https://claude.ai/artifact/HYiDrtKHDoxBGLsEiCP2q6 — update both when something changes. (The Claude Doc copy was NOT updated on 2026-12-09, so it is behind this file.)
