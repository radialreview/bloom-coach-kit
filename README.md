# Bloom Coach Kit

Gives a Bloom Growth OS coach a named personal assistant that delegates to specialists.

## Install

```
/plugin marketplace add radialreview/bloom-coach-kit
/plugin install bloom-coach-kit@bloom-coach-kit
```

Then run `/bloom-coach-kit:meet-your-assistant` and answer six questions.

Requires a paid Claude plan — the Code tab isn't available on the free tier.

## What's here

- `skills/meet-your-assistant/` — the interview + setup skill
  - `assets/persona-template.md` — the orchestrator written to `~/.claude/agents/`
  - `assets/personalities.md` — the four personality presets and their colors
  - `assets/roster.md` — specialist descriptions, in both persona and coach-facing wording
  - `assets/claude-md-template.md` — the folder activation block (see maintainer notes)
  - `assets/coach-memory-template.md` — seed for the coach's `memory/` folder
  - `assets/my-assistant-template.md` — the coach's cheat sheet
- `skills/add-a-specialist/` — grows the roster after the workshop; wires the persona's
  `Agent(...)` line, which is the step that silently breaks routing if skipped
- `skills/set-up-my-morning/` — creates the local weekday morning-brief task
- `skills/nightly-promise-sweep/` — creates the local nightly transcript sweep: files what the
  coach promised, updates what it knows about the people they met, leaves a morning list
- `skills/learn-my-voice/` — reads a sample of the coach's own sent email and Slack, writes a
  voice note the drafters read before they write, and tests it on messages held back
  - `assets/voice-note-template.md` — the note, written to `memory/writing-voice.md`
  - `assets/slack-drafter.md` — an optional specialist, written to `~/.claude/agents/`
- `skills/track-my-hours/` — billable hours per client, PDF invoices built from them, and
  nudges when one is due or unpaid. Plain files under `memory/billing/`. Python and a browser
  are optional helpers, never requirements
  - `client-template.md` — one client's billing details
  - `invoice-template.html` — the invoice, printed to PDF with headless Chrome or Edge
  - `active_time.py` — reads Claude Code session history to propose hours; skipped without Python
- `commands/projects.md` — the `/projects` view over the assistant's project notes
- `commands/promised.md` — the `/promised` view over what the coach owes, and to whom
- `agents/meeting-prep.md` — specialist; reads the named client's Bloom when it's connected
- `agents/scheduler.md` — specialist
- `agents/email-drafter.md` — specialist
- `agents/researcher.md` — specialist
- `evals/workshop-eval-cases.md` — manual test cases with pass criteria
- `workshop/` — facilitator materials, not part of the plugin

## Notes for maintainers

Plugin-provided agents ignore `hooks`, `mcpServers`, and `permissionMode` frontmatter.
The persona written by the skill lands in `~/.claude/agents/` instead, where those fields
work if we ever need them.

The persona is activated by exactly one mechanism: the `CLAUDE.md` block in the coach's folder,
which every session on every surface loads and which leaves the session's toolset intact. The
kit deliberately does **not** write an `agent` key into the folder's `.claude/settings.json` —
it did briefly, and the failure mode was nasty (verified both ways 2026-08-06): desktop GUI
sessions ignore the key, but headless scheduled-task runs honor it, load the persona as a real
agent, and mechanically enforce its `tools:` whitelist — stripping calendar/email connectors
from every routine while everything interactive looks fine. The setup and growth skills remove
the key if they find one from an older install.

Work-in-flight tracking is a **persona behavior first and a command second**. The persona
template teaches the project-note convention (`type: project` plus `state`, `next`,
`waiting_on`) and tells the assistant to answer "what have I got in flight?" in plain language.
`commands/projects.md` is an optional shortcut over the same behavior for people who like typing
commands — which is why the coach cheat sheet teaches the question and never the slash command.
The kit's promise to coaches is "no commands, no special syntax"; keep it that way.

`commands/` is the first command directory in the kit, so a cold install is worth checking once:
the commands should appear namespaced, the same way the skills do.

**Voice learning** (`learn-my-voice`) is the first skill that reads the coach's private
correspondence, and its decisions are load-bearing. **The note holds patterns and short scrubbed
fragments, never messages**: no message body is written to disk at any point, and names, companies
and figures are replaced before a fragment is kept. **No finding without three instances**, each
with its count, so a coach or a maintainer can check a claim; an absence counts only as a verified
zero. **Observed voice and wanted voice are separate sections**, or the drafter copies habits the
coach is trying to lose. **A few messages per surface are held back** (about one in five, two or
three, taken only from registers that can spare them) and used to test the note in Phase 6. The
test is mandatory, for the same reason the supervised first run is in `set-up-my-morning`. The
note is found through the hub pointer and by `email-drafter` reading it
by path, not by editing the persona, so the only persona edit the skill ever makes is the
`slack-drafter` chair, done the `add-a-specialist` way. A drafter on an older plugin ignores the
note and nothing errors: the drafters name the register they used in their Notes, and the skill's
test step reads that as the signal. The loop that learns from the coach's edits to real drafts is
banked in `phase-two/BACKLOG.md`, with the reason it isn't built.

**Teaching an existing specialist** (`add-a-specialist`) never touches a file in `agents/`. An
installed plugin's files are replaced on every update, so an edit there is lost without an error.
The new job goes in `memory/specialists/<name>.md`, and one **Also** line on the persona's roster
entry does two things: it routes the job, and it tells the persona to have the specialist read the
note. **The pointer lives in the persona, not in the agent files**, so the specialists every coach
already has don't change, and neither does setup. The `bloom-coach-kit:` prefix on the roster
decides which path applies. A bare name is the coach's own file in `~/.claude/agents/`, and that one
is edited directly.

**Promise tracking** is the same shape one level up. `nightly-promise-sweep` reads the day's
meeting transcripts and writes `type: promise` notes — `to`, `made`, `due`, `state`, `source` —
alongside dossier updates on the people the coach met. `commands/promised.md` is the shortcut over
those notes; the question "what did I promise?" is the thing the coach actually learns.

Two decisions in that skill are load-bearing and easy to undo by accident. **`due: unstated` is a
real value** — most promises are made without a date, and inventing one makes the coach late for
something nobody asked for. And the sweep **files the commitment, not the characterization**:
meetings contain speculation about people that should not end up in a memory file, so it records
what was promised and links the transcript for the rest.

**The notes follow the Open Knowledge Format, v0.2** (`GoogleCloudPlatform/open-knowledge-format`,
`SPEC.md`). Conformance itself asks for very little: every note's frontmatter has to parse, and
has to carry a `type`. But the kit also uses fields the spec defines, so it uses them the spec's
way:
- `stale_after` is a UTC timestamp (`2026-12-24T00:00:00Z`), not a bare date.
- `status` isn't used for work state. OKF reserves it for `draft | stable | deprecated`, so
  projects and promises say `state`. `/projects` and `/promised` still read `status` from older
  notes.
- Values containing a colon or a wikilink are quoted. Otherwise the block doesn't parse, and an
  unquoted `[[name]]` reads as a nested list.
- `title` and `description` are the spec's recommended fields. The hub's pointer line for a note
  is that note's `description`.

Two differences from the spec are deliberate. Links are `[[wikilinks]]` rather than markdown
links: they resolve by name, so a note can move between folders without breaking anything, and
both Obsidian and Claude's own memory use them. And the last-changed date is `updated:`, a plain
date, not OKF's `generated: { by, at }`. That field is provenance the coach doesn't need yet, and
it's banked in `phase-two/BACKLOG.md`. There's no `index.md` anywhere, which the spec allows.
`about-my-coach.md` is the hub, and it's read by path.

Model policy: the persona deliberately has no `model:` field (inherits the coach's session
model, works on every plan tier); the four specialists pin `sonnet`; scheduled-task runs are
created without a model and inherit the coach's app default. The coach-facing guidance for all
of this is one cheat-sheet entry: switch the picker to Sonnet if you hit usage limits.

Routine fine-tuning (support, not training): the desktop **Edit routine** dialog can set a
per-routine model, permissions, and working folder after creation — the `create_scheduled_task`
tool can't. If a coach's daily brief is eating their plan, Edit routine → Model → Sonnet 5.
Routines also fire with a randomized delay of several minutes, so never demo one by waiting for
its scheduled time — run it manually.

Scheduled runs and connectors (settled 2026-08-06, confirmed both directions): account
connectors (calendar, email, Slack) **are** available to local scheduled runs. Three gates, in
the order they actually bit: **(1) no `agent` key in the folder settings** — headless runs
honor it and the persona whitelist strips all connectors (see above; this was the real cause on
the dev machine). **(2) Per-task approvals** — grants made during a run are stored on the task
and auto-applied to future runs; the supervised first run where the coach approves the calls is
mandatory. **(3) Headless auth must be a claude.ai login** — API-key/console auth suppresses
connectors per the docs; rare, developer-machine territory (also check for shadowed stale
`claude` binaries on PATH — an npm leftover from February ran with separate empty auth here).
Task prompts search for connector tools by capability, never by server ID — connector names are
UUID-namespaced per account.

**Bloom** (0.9.0). A coach connects Bloom once, from their own coaching firm (Settings →
Connectors → `https://mcp.bloomgrowth.com/mcp`), and that one connection reads every client they
coach that has turned on AI access. Meeting prep reads the named client's Bloom for its brief,
and the morning brief can add a "clients worth a look" line from `list_client_meetings`. Three
rules hold everywhere and are written into each file that can reach Bloom (the persona, every
specialist that inherits connectors, the specialist template and the morning prompt), because a
scheduled run or a specialist reads only its own file. **Find Bloom by its tool names** (`list_my_clients`,
read tools that take `client`), never by server ID. **Name the client on every call and use an
answer only when its `client` label is that client**; anything else becomes a line under Gaps,
never data in the brief. **The kit only reads Bloom**: it never calls the create or update tools,
not even in the coach's own firm, where Bloom would allow them. Without Bloom, everything works
from notes as before. Personas written before 0.9.0 don't carry the Bloom line; the specialist
and the morning prompt carry the rules themselves, so nothing breaks.

Third-party marketplaces default to auto-update OFF. Tell coaches how to toggle it, or
re-run install after a release.

Run `/reload-plugins` after changing anything outside `SKILL.md`. `SKILL.md` edits are picked
up live; agents, the manifests, and `.mcp.json` are not.

The `<!-- bloom-coach-kit -->` marker in `persona-template.md` must stay below the closing `---`
of the frontmatter. Above it, the frontmatter stops parsing and every persona the skill writes
loses its name, roster, memory, and greeting.

`assets/roster.md` and the files in `agents/` have to be changed together — the roster file is
what the persona is told about its specialists.

## Tool declarations in specialists

`scheduler`, `email-drafter`, and `meeting-prep` deliberately omit the `tools` frontmatter
field so they inherit the coach's authorized connectors — MCP tool names vary per connector
and can't be safely enumerated in advance. `researcher` declares its tools explicitly
because it must NOT reach the coach's connectors; web and local files only.
