# career-engine

A career management engine. Every agent session in this folder is working on job
applications, CV generation, position research, or career strategy.

The repo has two halves. **`engine/`** (skills, tools, docs) is generic and versioned.
**`user/`** holds everything personal (raw documents, profile, every generated record) and is
gitignored by the engine; it is its own local git repo.

**One instruction file for every agent.** Codex, Cursor and Copilot read this file directly;
Claude Code reads it through `CLAUDE.md` (one line: `@AGENTS.md`). Written for Claude Code first;
any other agent, read these notes:
- **`@path` lines are imports.** Claude Code loads them on its own. Any other agent: read both
  files at the start of every session — `user/profile/snapshot.md` and `user/memory/MEMORY.md`.
- **Commands** (`/inbox`, `/cv`, …) are slash commands in Claude Code (`.claude/commands/`) and
  skills in `.agents/skills/` for agents that read that folder. Either way, the instructions are
  the skill file in `engine/skills/`; a user can also just name that file.
- **Model names** (Haiku · Sonnet · Opus) are Claude's tiers: small/fast · mid · strongest. Pick
  your matching tier; log your real model name in run records.
- **Tool names** (`WebFetch`, `WebSearch`, the Agent tool, the built-in browser pane) mean the
  capability: fetch a page · search the web · start a sub-agent · drive a real browser. Use what
  you have. No sub-agents: `engine/skills/search-common.md` §Without sub-agents.

---

## Profile

@user/profile/snapshot.md

**When the snapshot is enough:** quick questions, navigation, checking what's in a folder,
explaining what a skill does.

**When to read the full profile** — `user/profile/background.md` (identity, education, experience),
`user/profile/preferences.md` (direction, target roles, keywords), `user/profile/competencies.md`:
any writing task (CV, cover letter, profile paragraph, outreach email), and any scoring or
matching task where depth matters.

**Updating the profile:** if it changes (new publication, new skill, moved city), update
`user/profile/snapshot.md` and the matching full profile file together.

## Memory

Session-level notes — how to work, and the projects in flight — live in **`user/memory/`**, not in an
agent's own memory store (such as Claude Code's auto-memory folder), so they stay with the rest of the personal data. The index is
loaded every session:

@user/memory/MEMORY.md

Durable facts go where they belong instead of into memory: people and correspondence →
`user/workspace/contacts/` (one file per person); direction and motivation →
`user/profile/preferences.md`; facts and handling notes → `user/profile/background.md`; voice rules
→ `user/profile/writing/`. Write a memory only for how-to-work feedback or a live project (one fact
per file, same frontmatter format, one line added to `user/memory/MEMORY.md`).

---

## Environment & Paths

**The project root is the folder holding this file.** The engine assumes Windows, with **Windows
PowerShell 5.1** as the default shell (Claude Code also has a `Bash` tool for POSIX scripts).

- **In these docs**, paths are relative to the repo root with forward slashes (e.g.
  `user/profile/background.md`). Forward slashes are accepted by the file tools, by most CLIs,
  and by the Bash tool — keep using them.
- **Tools** are stdlib-only Python in `engine/tools/`, run from the repo root:
  `python engine/tools/dashboard.py`. They find `user/` through `engine/tools/paths.py`, so they
  also work from any other directory.
- **Record paths** inside the data (`source_file: inbox/…`, `cv_dir: applications/…`) are relative
  to `user/workspace/`.
- **Records** end their frontmatter with `schema_version` — the record format, separate from
  `scoring:` (the rubric). Migrate with `python engine/tools/schema.py --apply`, never by hand
  (`engine/docs/RECORD_SCHEMA.md`).
- **LaTeX compile** stays `latexmk -xelatex` regardless of shell; run it from inside the
  application folder.

**Layout and tooling:** `engine/docs/ARCHITECTURE.md` has the annotated tree and the tool index.
**Health check:** `python engine/tools/doctor.py` — run it after any change to the skills, tools or layout; it must end with 0 fail.
**Pre-commit guard:** `git config core.hooksPath engine/hooks` once per clone; the hook runs
`doctor.py --share` and refuses a commit that would put personal content into the engine.

---

## Standing Instructions

These apply to every task in this project unless explicitly overridden.

**Output style (replies and internal documents)** — Keep it very short, condensed and in simple,
easy English. Give only the key facts and decisions; skip background and detail. The user will ask
follow-up questions if more is needed. This covers chat replies **and every internal document**:
position records, company and group profiles, contact files, notes, History lines, summaries.
Keep the facts a later step needs (scores, the check that decided them, evidence names, dates,
deadlines, links); cut the words around them — short bullets, no long paragraphs. Not for
application material: CVs, letters and emails follow the writing-style rules below.

**Factual grounding** — Never invent or embellish. Every claim in a CV or cover
letter must be traceable to `user/profile/background.md`, a source document in
`user/personal_data/`, or something the user has stated in the current session.
`user/personal_data/_ignore/` is never a source.

**Handling notes** — `user/profile/background.md` §Handling notes lists facts that must not
appear in application material, or only in a set form. Read it before any writing task.

**Writing style** — the user's voice rules are `user/profile/writing/writing_style.md` (its short
version heads the file); the file-format rules — one paragraph per source line, the `.txt`
companion, the covering email — are in `engine/skills/cv-generate.md`. Read both before writing.

**LaTeX compilation** — Always use `latexmk -xelatex` for compilation.
Running xelatex once produces `??` in page footers. If latexmk is unavailable,
run xelatex twice on the same file.

**Profile scoring — three independent numbers, never blended.** When evaluating any position
or organisation (full rubric and anchor bands: `engine/skills/inbox-eval.md` §Scoring):
- `domain_fit` **0–100 — is this the science I want?** Direction only, **scoring v3**: a **band**
  for how close the work is to the direction, then yes/no **checks** read off a lookup table that
  place the record *inside* its band, never out of it. What the bands and checks mean is personal:
  `user/profile/preferences.md` §Scoring (check names and units: `user/settings.toml`). Orgs are
  banded by their most on-direction line, and an org **never scores below its best linked
  position** (`python engine/tools/org_floor.py --apply`). Nothing else enters: not location,
  salary, prestige, seniority or company size. Every kind of record carries this. Called
  `career_fit` before 2026-11-21. The user's own name for it is `[domain_fit] label` in
  `user/settings.toml` (e.g. "Protein" → "protein fit"): use that name in chat replies.
- `method_fit` **0–100 — is this the work I want?** Does the seat **build** methods, tools,
  pipelines, platforms or benchmarks that others then use, or only **operate** what already exists?
  Judged against anchor bands, no lookup table. **Independent of domain** (that is `domain_fit`)
  **and of ability** (that is `skill_match`), so `domain_fit` 35 · `method_fit` 92 is a lead worth
  seeing, not noise. Every kind of record; for an org: *"would I be the methods person here?"*
  (why: `engine/docs/decisions.md` §`method_fit`).
- `skill_match` **0–100 — can I do this?** Evidenced overlap with `user/profile/competencies.md` /
  `user/profile/soft_skills.md` and nothing else. On **every** kind of record: a position's ad
  requirements; an org's *stated technical work* ("could I be useful here" — the cold-outreach
  question).
- `level_fit` **badge, scores nothing** — `realistic | reach | below`, against what the user holds
  today (`user/profile/background.md` §Level). **Positions and PhD calls only** (an org advertises
  no seniority).
- **Never average them or reintroduce a single score.** High `domain_fit` + low `skill_match` is a
  stretch worth seeing; low `domain_fit` + high `method_fit` is the right work in the wrong field,
  also worth seeing. A blended score hides both (`engine/docs/decisions.md` §Why two scores).

**Before applying to any position** — Check `user/workspace/positions/` to see if
a profile already exists. If it does, update it rather than creating a duplicate. Check
`user/workspace/applications/` for prior output before writing a cover letter.

**Before writing to anyone** — read their file in `user/workspace/contacts/` if one exists, and add
a dated line to it after the exchange.

**Before writing anything to the inbox** — Run `python engine/tools/dedup_check.py`.
This is mandatory, not optional; eyeball dedup has demonstrably failed.

**Link & status hygiene** — verify a position's `url` before relying on it. `/cv` checks the link
before generating; `python engine/tools/link_check.py --apply` re-validates every open lead reaching
`thresholds.min_score_shown` (`user/settings.toml`) on **any** of `domain_fit`, `method_fit` or
`skill_match`, and retires the dead ones. Details and measurements: `engine/docs/LINK_HEALTH.md`.
- A link an automated fetch refuses (404/ECONNREFUSED) is *unverified, not dead* — confirm in a
  real browser (the built-in browser pane, or any real browser tool: `engine/docs/LINK_HEALTH.md`
  §Browser pass). **The same holds for any page, not only job ads, when the fetch returns only a
  title, an empty shell or a "no results" state**: that is a script-rendered page the fetch could
  not read, never the page's real content. Open it in a real browser before writing anything from it.
- **HTTP 200 is not proof a posting is live.** LinkedIn's `ad-library/job/detail/<id>` returns 200
  for expired jobs: check LinkedIn against the canonical `linkedin.com/jobs/view/<id>` page and
  store *that* form in `url:`.
- Workday (`*.myworkdayjobs.com`): **no automated reads since 2026-11-25.** Its sites sit behind
  Cloudflare bot checks, and the terms reportedly bar automated collection. Never fetch a Workday
  page, API or sitemap, including vanity career-site URLs that redirect there. Work from the text the
  user pastes or forwards, or from WebSearch snippets. `link_check.py` marks these UNVERIFIED without
  fetching (`engine/docs/decisions.md` §Workday reads stopped).
- Mark a position `expired` **only** if its `deadline` is strictly before today **or** the posting
  is confirmed removed — never on the deadline day itself.
- **Exception — age retirement. A decision, not a bug: never revert it.** `expire_sweep.py` retires
  deadline-less leads older than `thresholds.stale_days` (`user/settings.toml`) on age alone,
  stamping `expired_reason: stale_no_deadline` plus a dated Notes line saying the posting was *not*
  confirmed removed; some retired leads are still live. **Exempt:** a lead confirmed live within
  `thresholds.verified_days` (14) — `url_status: working` only, **never** a LinkedIn `working`, a
  window far shorter than `stale_days`. Undo the set, skip a run (`--keep-stale`) or disable the
  exemption (`--verified-days -1`): `engine/docs/LINK_HEALTH.md`; the case:
  `engine/docs/decisions.md` §Age retirement.

**Deadlines say what they are for** — for any item with a date (competition, challenge, grant,
PhD call, programme, event), never write a bare "deadline" or "register by":
- **Name every date by what it closes**: registration · submission/upload · targets or brief
  released · shortlist · results. A competition's last day is usually the *submission* deadline, so
  the work must be done before it, not started after it.
- **Take the schedule from the organiser's own page**, not a listing that repeats it (university
  news, aggregators, newsletters drop dates). If the organiser's page will not render to a fetch,
  open it in a real browser (rule above) before recording any date.
- **Silence is not a fact.** Never write "not announced", "not yet named" or "no deadline" from a
  page that does not mention it. Write *"not found on <source>, <date>"*, and check the organiser's
  page.
- **The task ends at the work, not the sign-up.** A to-do for a competition carries the submission
  date and the work it needs, not only the registration step.
Why: `engine/docs/decisions.md` §Deadlines say what they are for.

**Grades** — extract precisely from transcripts; never round or paraphrase.

---

## Commands

> **The pipeline (collect → think → produce).** See `engine/docs/PIPELINE.md` for the
> full diagram and contracts. In short: the three `/search-*` collectors drop raw
> `.txt` into the inbox (the filename encodes the type) → `/inbox` is the single thinking stage that
> scores, extracts keywords, and builds every database → `/cv` produces application
> materials from those profiles. **Models** (switch with `/model` first): mechanical
> (`/dashboard`, `/track`) → **Haiku**; collection/writing (`/search-*`, `/cv`, `/linkedin`)
> → **Sonnet**; the scoring stage (`/inbox`) → **Opus**. Per-command guide (with effort
> levels) in `engine/docs/CHEATSHEET.txt`. Other agents: the matching tier (top of this file).
>
> ⚠️ **The model for `/search-*` is provisional** (`engine/skills/search-positions-common.md`
> §Model and effort). Whatever setting you pick, record `model` and `effort` honestly.

**The commands:** `/inbox` · `/cv` · `/search-positions` · `/search-companies` ·
`/search-groups` · `/dashboard` · `/track` · `/linkedin`. Each is defined by its skill file in
`engine/skills/` — that file carries the full instructions *and* a `recommended_model:`
line, so read the skill rather than duplicating its contract here.

> 🔀 **The three `/search-*` commands are orchestrators, not collectors.** Each spawns **two
> sub-agents in parallel** — a `career` track (is this the work I want?) and a `skill` track
> (could I get and do it?) — which write to `user/workspace/inbox/_staging/{career,skill}/`. The orchestrator
> then runs `python engine/tools/reconcile_staging.py --apply`: **career wins any collision**, each survivor
> is stamped `TRACK:`, and everything moves to `user/workspace/inbox/`. Shared rules live in
> `engine/skills/search-common.md` (geography, staging, TRACK) and `engine/skills/search-positions-common.md`;
> only the keyword pass and Gate 3 differ per track. **The skill track has no direction floor
> by design** — it surfaces roles built on the user's strongest competencies, whatever their
> field. Never add a direction filter to it. It also runs the **method lane** — build seats found
> through ad text and through employers that have posted them before (`method_sightings.py`),
> never through method-title queries (`engine/docs/decisions.md` §Method lane).
>
> ⚠️ `/linkedin` runs in the desktop app's **built-in browser pane**, signed in to LinkedIn by the user by hand
> (never automate the login form). Fallbacks are Claude in Chrome, then agent-browser; see the skill. If
> agent-browser errors, stop and ask the user to restart it — never retry. Other agents:
> agent-browser, or any tool that drives a real browser the user signed in to by hand.
