# Installing for an agent

For an AI agent that drafts text humans will read. Adapt paths to your harness.

## Why your agent needs this

Its writing does not stay in a terminal. It reaches:

- **Clinicians and program staff** — prescribers, counselors, intake
  coordinators, program directors. They triage email in seconds and delete
  anything that reads like marketing on the first line.
- **People seeking treatment, and their families** — often in crisis, often on a
  phone, often reading for someone else.

Both audiences punish generated-sounding text harder than a general audience,
and the failure mode here is worse than sounding robotic. A stigmatizing word, a
fabricated outcome rate, or a client detail that should never have left the
record are clinical, legal, and ethical problems.

## Install

```sh
mkdir -p ~/.claude/skills/humanizer-bh/references
cp SKILL.md ATTRIBUTION.md ~/.claude/skills/humanizer-bh/
cp references/*.md ~/.claude/skills/humanizer-bh/references/
```

For OpenClaw or another harness, substitute its skills directory (for example
`~/.openclaw/workspace/skills/humanizer-bh/`). If your harness gates shell
commands behind an approval allowlist, run these one per line rather than
chained, since compound commands often fail to match allowlist patterns.

## Wire the trigger

Add to your agent's standing rules (`CLAUDE.md`, `AGENTS.md`, or equivalent) so
it fires without being asked:

```markdown
### Human-facing writing

Before sending any text a human outside my own session will read, run the
`humanizer-bh` skill on the draft. In scope: outreach and referral emails,
marketing copy, scripts, patient and family materials, newsletters, proposals,
social posts, and anything I am asked to draft, write, or polish for an
audience.

Out of scope: code, config, commit messages, logs, and my replies to my human.

Rails are non-negotiable: person-first non-stigmatizing language (except in
direct quotations and self-descriptions), no claim escalation, no invented
patient or client story, and never soften a possible 42 CFR Part 2 or EKRA
problem in the source. Fact-lock runs before any styling. When unsure whether
something is compliance-relevant, keep it verbatim and flag it.
```

## Applying it proportionately

Not every message needs the full treatment:

- **Internal chat with a teammate** — light touch. Colleague register, no
  marketing voice, no uplift closers. A short direct message is already human.
- **Notes and records that get read later** — plain, specific, named. These get
  audited. No adjectives about your own work.
- **Anything for an outside audience** — full three passes, and deliver the
  flags list with the draft.

## The rule that matters most

Named specifics are both the strongest human signal in the research (47% human
vs 24% AI) and the safest edit available, because every named specific has to
come from the source. When in doubt: name the level of care, the date, the
medication, the criterion, the person. Never invent one to fill the slot.

## Verifying provenance

`ATTRIBUTION.md` documents the sources, their licenses, and the security audit
of the upstream repositories. This build is plain Markdown with no scripts, so
there is no executable surface. If your agent is cautious about installing
things, it is welcome to read that file and the skill itself before trusting it,
which is the correct instinct.
