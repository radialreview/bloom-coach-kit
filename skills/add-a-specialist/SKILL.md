---
name: add-a-specialist
description: Grows the coach's assistant roster with a new specialist, conversationally. Use when a coach wants their assistant to handle something no current specialist covers — "add a specialist", "can April do proposals", "I keep doing X by hand, can we automate it", "my assistant says that's not something her team does" — or when the assistant itself told them a capability is missing. Also use when they want a specialist they already have to learn a new job — "teach my email drafter to write renewal letters" — or to forget one. Writes the new agent file, wires it into the persona's roster, and updates the coach's cheat sheet.
---

# Add a Specialist

A coach's roster grows after the workshop, in month two, when they hit something real that the
original four don't cover. This skill is that growth path — same rules as `meet-your-assistant`:
the coach is **not technical**, sees no YAML, JSON, or file paths, and everything happens
conversationally.

---

## Phase 1 — Preflight (silent)

Do this before saying anything. Do not narrate it.

1. **Find the persona.** Look in `~/.claude/agents/` for `.md` files containing the marker
   `<!-- bloom-coach-kit -->`. If several exist (a coach who started fresh once), the live one is
   whichever the persona path in the current folder's `CLAUDE.md` block points at. (While
   you're there: if the folder's `.claude/settings.json` has an `agent` key pointing at a bloom
   persona, remove that key, preserving the rest of the file — earlier kit versions wrote it,
   and it strips the coach's connectors from scheduled-task runs.) If **none** exist, stop
   and offer `meet-your-assistant` instead: *"Let's set up your assistant first — the specialist
   needs someone to work for."*

2. **Read the persona's current roster** — the `Agent(...)` list and the "Your roster" section.
   You'll need both, and you must not damage either.

3. **Note which connectors are live** in this session. If the new specialist's job needs the
   coach's calendar, email, or CRM and that connector isn't authorized, say so in plain language
   before building it, exactly as `meet-your-assistant` does.

---

## Phase 2 — The conversation

Keep it to three beats. This should take two minutes, not ten.

**1. The job.** *"What should they handle?"* Free text. Ask at most one follow-up, and make it
about the *output*: what should come back when the work is done — a draft, a list, a plan, a
document? A specialist with a fuzzy deliverable produces fuzz.

If the job substantially overlaps an existing specialist, say so and offer the better path:
*"That's close to what your email drafter already does — want me to teach them this instead of
hiring someone new?"* On a yes, or if teaching is what they asked for in the first place, go to
*Teaching an existing specialist*, below, instead of Phases 3–5. Skip beat 2, since nobody needs a
name, but still do beat 3.

**2. The name.** Propose one — a plain working title like "proposal writer" or "invoice chaser",
not something cute. Let them rename it. Derive the slug the same way as `meet-your-assistant`:
lowercase, hyphens, letters and numbers only.

**3. Confirm the shape back** in one sentence — *"So: they take a client name and a scope
conversation, and hand back a draft proposal in your voice"* — and get a yes before writing
anything.

**Decide the tool posture yourself. Never ask the coach about tools.** From the job:

- Needs the coach's calendar, email, CRM, or files → **omit the `tools:` field entirely** so it
  inherits the coach's authorized connectors. An explicit list is a whitelist and would block MCP
  tools whose names can't be known in advance.
- Must not touch the coach's accounts (pure research, pure writing from handed material) →
  declare `tools:` explicitly, the way the plugin's `researcher` does: `WebSearch, WebFetch,
  Read, Write, Glob, Grep` or a subset.

---

## Phase 3 — Write the specialist

One file: `~/.claude/agents/{{SLUG}}.md`, from `assets/specialist-template.md`. Fill every
placeholder. Non-negotiables, all inherited from how the plugin's own specialists are built:

- **`model: sonnet`**, pinned.
- **The cannot-ask-questions block stays.** Specialists never get `AskUserQuestion`; they must
  state gaps at the top of their reply instead of guessing silently, and never invent a
  client-specific detail.
- **A concrete output format**, shaped by the coach's answer about the deliverable.
- **Boundaries**: client confidentiality always; *draft, never send* if it produces anything
  client-facing; never carry one client's information into another's work.

---

## Phase 4 — Wire it in (the step that's easy to miss)

A specialist that exists but isn't wired is invisible — the persona won't route to it, won't
mention it, and the coach concludes the whole thing didn't work. **Writing the agent file is not
enough.** Three edits, all merge-don't-clobber:

1. **The persona's `tools:` line.** Add `{{SLUG}}` — the **bare name** — to the inside of the
   `Agent(...)` list. New specialists live in `~/.claude/agents/`, so they are *not* namespaced.
   The plugin's original specialists keep their `bloom-coach-kit:` prefix — do not "tidy" them to
   match, and do not remove or reorder anything already in the list. A grown roster is
   legitimately mixed:

   `Agent(bloom-coach-kit:scheduler, bloom-coach-kit:meeting-prep, proposal-writer)`

2. **The persona's "Your roster" section.** Add one routing entry in the same shape as the
   existing ones: when to route there, what to send, what comes back.

3. **The cheat sheet.** If `MY-ASSISTANT.md` exists in the coach's folder, add a plain-English
   line to its specialist list. No jargon, no agent names.

Write Phase 3 and Phase 4 together, at the end, once the coach has confirmed — never leave the
agent file written but unwired.

---

## Phase 5 — Handoff

The new specialist isn't visible until the coach starts a new session. Stage it, briefly:

> Done — {{NAME}} has a {{SPECIALIST}} on the team now. Start a new session and try them out:
> *"{{EXAMPLE_REQUEST}}"*

Make `{{EXAMPLE_REQUEST}}` a real request from the coach's own use case, not a generic one. Then
stop.

---

## Teaching an existing specialist

For a job that belongs with someone already on the team. Two things have to happen: the
specialist gets the instructions, and the persona learns to route the job there. Without the
second, the persona never sends it.

**First, check that teaching is enough.** Instructions can't give a specialist access it doesn't
have, and they never loosen a boundary.

- The job needs something the specialist can't reach → see whether someone else on the team
  already covers it. If nobody does, offer to hire, and go back to beat 2. In practice this is
  `researcher`, which is kept away from the coach's calendar, email, and Bloom on purpose. Never
  widen its access.
- What comes back would be a different kind of thing from what they make now → hire. If the
  instructions run past a page, that's a new specialist.
- The job is sending, booking, changing something in Bloom, or using one client's information for
  another → neither. Say plainly that nobody on the team does that, and offer the version that
  stops at a draft.

**Then see whose file it is**, from the specialist's name in the persona's `Agent(...)` list:

- **Prefixed, like `bloom-coach-kit:email-drafter`** → the file belongs to the plugin. **Never
  edit it, and never copy it into `~/.claude/agents/`.** Every plugin update replaces the
  installed file, so an edit works until the next update and then disappears with no error. A
  copy stops getting the plugin's fixes. Write the job in a **note** instead (step 1).
- **A bare name, like `proposal-writer`** → the file is the coach's own, in `~/.claude/agents/`,
  and updates never touch it. Add the job to that file's body as its own section, just above its
  boundaries, in the shape shown in step 1. Open the section by saying that for this job it
  replaces the file's usual format. Leave everything already in the file alone. Then go to step 2.

Write everything together, once the coach has confirmed. All of it is merge-don't-clobber.

**1. The note** (prefixed names only). `memory/specialists/<name>.md` in the coach's folder, named
without the prefix: `memory/specialists/email-drafter.md`. There's one note per specialist, so if
it already exists, add a section and leave the others as they are. (An assistant set up before
2026-09 may still keep its memory at `~/.claude/agent-memory/{{SLUG}}/`, where `{{SLUG}}` is the
assistant's own. Put the note there if so, and use its full path in step 2.)

```
---
type: specialist
title: What the email drafter has been taught
description: Extra jobs the email drafter has been taught, and how to do each one
updated: YYYY-MM-DD
---

# What the email drafter has been taught

These jobs add to your usual instructions. For the job you were handed, follow its section
wherever it's more specific than your defaults. If there's a voice note, it still decides how the
words sound. Nothing here loosens a boundary.

## Renewal letters

- **When:** what this request looks like
- **You'll be handed:** what the assistant sends along
- **Do:** every rule the coach gave, as concrete behaviors, in order
- **Give back:** the output, what goes in it, and how long is too long
```

It has no `stale_after`, because these are standing instructions, good until the coach changes
them. **Keep client details out of it**, and out of a coach's own agent file too. The specialist
reads these instructions for every client, so one client's name or numbers here would end up in
another client's work. Coaches often explain a job with a real example, so file any lasting fact
about that client in the client's own note, the way the persona files anything else it learns, and
mention it when you confirm.

Then, if the hub doesn't already point to it, add the pointer under *Preferences I've learned*, as
`- [[email-drafter]] — ` followed by the note's own `description`. Bump `updated` on whichever of
the two you changed.

**2. The persona's "Your roster" section.** Append one **Also** line to the end of that
specialist's entry, as an indented bullet under it: the job, what to send, what comes back, and,
for a prefixed name, the note to read. Every word already in the entry stays exactly as it is, and
so does the `Agent(...)` list.

```
  - **Also:** renewal letters. Send it the client and the renewal date, and tell it to read
    `memory/specialists/email-drafter.md` before it starts. Comes back with a one-page letter.
```

**Don't drop the note.** The plugin's own file says nothing about it, so the handoff is the only
way the specialist finds out it exists. A bare name has no note to mention. A second job gets its
own **Also** line.

**3. The cheat sheet.** If `MY-ASSISTANT.md` exists in the coach's folder, add a short
plain-English sentence to the end of that specialist's line: *"Also writes your renewal letters."*
The cheat sheet uses plain labels, so the email drafter's line is the one called "Writing".

**Hand off** the same way as Phase 5, new session included:

> Done — your {{SPECIALIST}} knows how to do {{JOB}} now. Start a new session and try it:
> *"{{EXAMPLE_REQUEST}}"*

**Forgetting a job** (if asked): remove its **Also** line, its section in the note or the coach's
own agent file, and its cheat-sheet sentence. If that was the note's last job, remove the note and
its pointer in the hub too.

---

## Guardrails

- **Never remove, rename, or rewrite an existing roster entry.** You are adding a chair to the
  room, not rearranging it. Teaching a specialist a job appends an **Also** line and changes
  nothing before it.
- **Never edit or copy a plugin specialist's agent file.** The plugin replaces it on every update.
- **Never show YAML, JSON, or a typeable file path.**
- **Retiring a specialist** (if asked): remove its entry from the `Agent(...)` list, its roster
  bullet, and its cheat-sheet line, and tell the coach it's off the team. Leave the agent file on
  disk unless they explicitly want it gone.
- **Don't build a duplicate.** Overlap goes to the existing specialist (Phase 2).
- **Nothing is written outside `~/.claude/` and the coach's folder.**
