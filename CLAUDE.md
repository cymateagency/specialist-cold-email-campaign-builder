# Cymate GTM Pipeline

Takes a Cymate client from onboarding to a draft Smartlead campaign without Clay, in four stages.
Each stage has its own skill and folder, so one stage can be run or changed without touching the others.

## The stages

| # | Stage | Skill | Folder | Gate |
|---|---|---|---|---|
| 1 | Onboarding: onboarding form, call, PMF matrix or typed context -> `client_context.md`, `icp_brief.md` | `cymate-1-onboarding` | `stages/1-onboarding` | **CSM picks group + offer** |
| 2 | Lead list: AI Ark search reviewed in the app, pull, clean, email waterfall -> `verified.jsonl` | `cymate-2-lead-list` | `stages/2-lead-list` | **CSM approves the search and pull size** |
| 3 | Copy: framework from context, brief, Octave agents, QA, approvals -> `copy.jsonl` | `cymate-3-copy` | `stages/3-copy` | **CSM approves 5+ examples, then the client approves** |
| 4 | Campaign: exports the approved copy for the `campaign-builder` skill (Jairo's SOP builder), which builds the DRAFT + goal subsequence | `cymate-4-campaign` | `stages/4-campaign` | **CSM starts it** |

`campaign-pipeline` runs them in order. Stages hand off through files in `runs/<client>/<campaign>/`; `state.json` records stages, approvals and spend. Resume from the first stage not done.
Shared helpers (HTTP, Airtable keys, run state, signature) are in `lib/common.py`. A change inside one stage folder doesn't affect the others; a change in `lib/` affects all.

## Keys

No key is ever written into this repo, a chat, or a run folder.
The only local secret is `AIRTABLE_TOKEN` (env var, or saved with `setx` on Windows). `lib/common.py` reads every other key from the Airtable Clients table, matching the `👨‍💻 Business` column exactly:
- Per client (the client's row): Smartlead API key, and its Octave API key, which runs the template agents. The script checks the key's workspace through the row's `Octave MCP URL` and refuses one from a workspace without the agents.
- Shared (the row named in `config.json` -> `airtable.cymate_record`, currently `Juan-Test` while testing; the `Cymate` row is kept for internal campaigns): AI Ark key and webhook URL, LeadMagic, Icypeas, MillionVerifier, BounceBan, and an Octave API key used when a client's row has none. Which Airtable column holds each is in `config.local.json` -> `airtable.shared_fields`.
- IDs: this repo is public, so the Airtable base, table and field IDs and the Octave workspace and agent IDs live only in the git-ignored `config.local.json` (copy `config.example.json`, fill in every `XXXX`). `config.json` keeps the shared settings and no IDs. Never put an ID back into a tracked file, a doc or a test; tests use fake IDs.

## Source of truth for copy

The campaign brief Claude writes with the CSM (from the onboarding inputs and what the CSM approves) is the only source of truth about a client. The Cymate Octave workspace holds many clients' entities; the template agents are told to ignore all of them and use only the brief. Never attach Octave library entities, motions or playbooks to the template agents.

## Rules that always apply

- Lead lists: `stages/2-lead-list/reference/lead_rules.md`. AI Ark payload keys: `stages/2-lead-list/reference/aiark_payload_map.md`.
- Copy: `stages/3-copy/reference/frameworks.md` (frameworks, how to pick, house style, agent lessons).
- Smartlead: the `campaign-builder` skill owns the SOP (settings, subsequence, checklist); `stages/4-campaign/reference/smartlead_defaults.md` says what this repo adds. Check the client's live campaigns before writing copy.
- Copy is only written for contacts that passed the ICP check and email verification.
- Every paid step states its cost before it runs and reports what it spent after.
- No copy reaches Smartlead before the CSM approved 5+ examples and the client approved them.
- Never start a campaign. Builds end as DRAFT; the CSM starts it.
- Keep replies short. Deliver one complete file per request, never partial files.
- Run `python tests/test_offline.py` (no keys, no credits) after changing any script.

## Client folders and the logging rule (`clients/`)

Client-specific rules live in `clients/<slug>/`, one folder per client (`clients/README.md` explains the format; `clients/_template/` is the starting point for a new client).

**Client logging is OFF in this repo while it is public.** Anything committed here can be read by anyone. Until Wesley makes this repo private, do not save private client facts here (contacts, offers, campaign details, unpublished work, approvals, internal notes, anything a client told us in private). Save them in the client's folder in the matching private specialist repo (`specialist-ai-search` or `specialist-video-editing`) by that repo's logging rule, or hold them and flag them to Wesley. The steps below apply only once this repo is private.

Whenever a team member in Slack gives client-specific info or a special request for this kind of work (a brand guideline, a theme, colors, fonts, an SEO request, a style note, anything that should still hold next time):

1. Save it into that client's folder in this repo, in the file that fits (`brand.md`, `standing-requests.md`, or a file that `INDEX.md` points to). If the client has no folder yet, copy `clients/_template/` to `clients/<slug>/` first and fill in `INDEX.md`.
2. Append a dated entry to `clients/<slug>/REQUESTS.md`, newest on top: date, who asked (Slack name and channel), what they asked, decisions, links.
3. Open a pull request with the change: commit it on a new branch (for example `clients/<slug>-<topic>`, message `clients/<slug>: <what changed>`), push that branch, open a pull request against `main`, and post the link. Never push client facts straight to `main`, even with admin rights that could bypass the branch rules.

- Headless runs started by `run-agent.sh` never push: they list new client facts in a `CLIENT-FACTS:` block at the end of the answer, and Dawg saves them by this rule (while this repo is public: in the matching private specialist repo, or held and flagged).
- Never save passwords, keys or tokens in a client folder; write where they live instead.
- `clients/<slug>/` holds what lasts across campaigns; `runs/<client>/<campaign>/` stays the per-campaign working folder. Read the client's folder before writing the campaign brief.
