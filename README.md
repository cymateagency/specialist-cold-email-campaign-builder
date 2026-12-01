# Cymate GTM Pipeline (Claude Code)

GitHub: `cymateagency/specialist-cold-email-campaign-builder` (renamed from `campaignBuilder` on Nov 30, 2026; the cold email campaign builder specialist).

From client onboarding to a draft Smartlead campaign, without Clay, in four stages that can each be run and changed on their own.

| Stage | What it does | Ask Claude |
|---|---|---|
| 1 Onboarding | Reads the onboarding form, onboarding call, PMF matrix, or a typed description; writes the client context and ICP brief; the CSM picks the group and offer | "onboard Acme" |
| 2 Lead list | Builds the AI Ark search (reviewed in the AI Ark app), pulls, cleans (dedupe, gateways, off-target), finds and verifies emails | "build the list for Acme G1" |
| 3 Copy | Picks the framework from the context, writes the brief, generates each lead's email with the Octave template agents, checks it, CSM approves 5+ examples, client approves (feedback rounds) | "write the copy for Acme" |
| 4 Campaign | Exports the approved copy for the `campaign-builder` skill (Cymate's Smartlead SOP builder, by Jairo), which builds the DRAFT with its goal subsequence and runs the SOP checklist | "build the Smartlead campaign" |

Or "build a campaign for Acme" to go through all four. Claude stops at every gate.

## Setup (once per machine)

1. Install Claude Code, clone this repo and open it: `git clone https://github.com/cymateagency/specialist-cold-email-campaign-builder.git`, then `cd specialist-cold-email-campaign-builder` and `claude`
2. Python 3.10+ (standard library only). Commands use `python`; on macOS/Linux use `python3` if `python` is missing. On Windows `python3` opens the Microsoft Store: use `python`.
3. Airtable token with `data.records:read` on the Cymate base. Every other key is read from Airtable.
   - Windows (PowerShell, once): `setx AIRTABLE_TOKEN "pat..."`, then restart the terminal and Claude Code.
   - macOS/Linux: `export AIRTABLE_TOKEN=pat...` in your shell profile.
4. Airtable and Octave IDs: copy `config.example.json` to `config.local.json` and replace every `XXXX` value with the real ID (ask Wesley or Jairo). `config.local.json` is git-ignored: this repo is public, so the base, table, field, workspace and agent IDs stay out of git. `lib/common.py` merges `config.example.json`, `config.json` (the shared settings) and `config.local.json`; set `CAMPAIGN_BUILDER_CONFIG` to use a local file somewhere else. A step that needs a missing ID stops and names it.
5. Check: `python lib/check_setup.py "<a client name>"` should end with `Ready.` (it never prints keys).
6. Optional: connect the AI Ark, Octave, Airtable and Fathom MCP servers in Claude Code (catalog lookups, agent edits, call transcripts).
7. Stage 4 uses the `campaign-builder` skill from the Cymate Claude org (Node 18+ for its scripts).

Where the keys live (Airtable Clients table): each client's row has its `🗝️ Smartlead API key` and `Octave API Key`; the shared keys (AI Ark, LeadMagic, Icypeas, MillionVerifier, BounceBan, AI Ark webhook) are on the row named in `config.json` -> `airtable.cymate_record`, in the columns listed under `shared_fields` in `config.local.json`.

## Changing one stage

Everything a stage needs is in its folder: scripts, `reference/` rules, `templates/`, and its skill in `.claude/skills/cymate-<n>-<stage>/SKILL.md`.
To change the copy, edit `stages/3-copy/` and its skill only. `lib/common.py` is shared by all stages.
After any change: `python tests/test_offline.py` (simulates every stage with fake APIs, no keys, no credits) should print `ALL PASS`.

## Layout

```
CLAUDE.md                       rules Claude always follows
config.json                     shared settings: test row name, slot names, held gateways (no secrets, no IDs)
config.example.json             shape of the Airtable and Octave IDs (placeholders)
config.local.json               the real IDs (git-ignored, one copy per machine)
lib/                            common.py (HTTP, Airtable keys, run state, signature), check_setup.py
stages/1-onboarding/            client context template
stages/2-lead-list/             AI Ark payload + pull, Smartlead export, clean, email waterfall, tests
stages/3-copy/                  octave_copy.py, approvals.py, frameworks reference
stages/4-campaign/              export_for_builder.py (inputs for the campaign-builder skill)
.claude/skills/                 one skill per stage + campaign-pipeline (all stages)
tests/test_offline.py           whole-pipeline simulation
runs/                           per-campaign working files (git-ignored: contacts and copy stay local)
clients/                        one folder per client: brand, standing requests, request log, approved examples (clients/README.md)
```

## Working on it together (GitHub)

`runs/`, `.cache/`, `config.local.json` and any `.env` are git-ignored, so no contact data, keys or IDs go to GitHub.
Pull before you start (`git pull`), commit small changes per stage with a message that names the stage (`copy: ...`), push, and run the offline test before pushing.

## Client folders and the logging rule

**Client logging is OFF here while this repo is public:** save private client facts in the client's folder in the matching private specialist repo (`specialist-ai-search` or `specialist-video-editing`), or hold them and flag them to Wesley. Once it is private: when a team member in Slack gives client-specific info or a special request (brand, tone, offers to avoid, list rules), save it in `clients/<slug>/` (copy `clients/_template/` for a new client), add a dated entry to its `REQUESTS.md` (who asked, where, what, decisions), and open a pull request (never push client facts straight to `main`). Full rule: `CLAUDE.md`. Format: `clients/README.md`.
