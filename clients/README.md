# Client folders

One folder per client: `clients/<slug>/`. The slug is lowercase with hyphens (`agency-workplaces`, `cymate`, `veery`) and is the same in every specialist repo. Each specialist repo keeps only what its kind of work needs; brand facts are copied into every specialist repo that works for the client.

| File | What it holds |
| --- | --- |
| `INDEX.md` | Short overview of the client and what each file in the folder holds. Read it first. The run-agent loader needs it: `CLIENT=<slug> run-agent.sh ...` loads `clients/<slug>/` from the target repo, plus `brand.md` from the other specialist repos. |
| `brand.md` | Brand guidelines: colors, fonts, logo, tone, do and don't. |
| `standing-requests.md` | Special requests and standing preferences for this kind of work. |
| `REQUESTS.md` | Running request log, newest on top: date, who asked (Slack name, channel), what they asked, decisions, links. |
| `examples/` | Approved examples and assets. Small files only; link big media instead of committing it. |
| `client.json` | Not kept here: this repo is public. The routing entry (aliases, Slack channels, contacts, CSM bot) lives in the client's folder in the private specialist repos. |

The standing preferences file is `standing-requests.md`, not `requests.md`: on macOS, where file names ignore case, `requests.md` and `REQUESTS.md` would be the same file and overwrite each other.

Other files are fine when `INDEX.md` lists them (for example a status file or a style spec).

## How this fits the pipeline
- `clients/<slug>/` holds what lasts across campaigns: brand, standing copy and list preferences, the request log, approved examples.
- `runs/<client>/<campaign>/` stays the per-campaign working folder (git-ignored: contacts and copy stay local). The campaign brief written with the CSM is still the only source of truth for that campaign's copy; read the client folder before writing it.
- Keys stay in the Airtable Clients table, never here.

## How to add or update
- New client: copy `clients/_template/` to `clients/<slug>/`, replace every `<...>`, and list each file in `INDEX.md`.
- Every new client fact or special request from the team: follow the logging rule in this repo's `CLAUDE.md`. While this repo is public, client logging is OFF (see below). Once it is private: save it here, add a dated entry to `REQUESTS.md`, and open a pull request (never push client facts straight to `main`).
- Facts carry a date and a source. Unknown = TBD. Never invent. A changed fact gets marked SUPERSEDED, not deleted.
- No passwords, keys or tokens here, ever. Write where a credential lives instead.

## The specialist repos
- `specialist-graphic-design`: graphics, carousels, banners, social posts
- `specialist-video-editing`: long form, shorts, thumbnails and packaging
- `specialist-ai-search`: SEO, AI search (AEO), blog posts and the client's site
- `specialist-cold-email-campaign-builder`: lead lists, copy and Smartlead campaigns

These folders replace the shared client brain (`cymate-brains`, now `internal-brains`), retired on Nov 30, 2026. Its history stays in that repo's git log.

## This repo is public
- **Client logging is OFF in this repo while it is public.** Anything committed here can be read by anyone. Until Wesley makes this repo private, do not save private client facts here (contacts, offers, campaign details, unpublished work, approvals, internal notes, anything a client told us in private). Save them in the client's folder in the matching private specialist repo (`specialist-ai-search` or `specialist-video-editing`) by that repo's logging rule, or hold them and flag them to Wesley.
- The Airtable and Octave IDs are not in git either: they live in the git-ignored `config.local.json` (see `config.example.json`).
