# humanizer-bh

An agent skill that removes AI writing tells from human-facing text, calibrated
for **behavioral health and substance use disorder** audiences: clinicians,
program staff, payers, patients, and families.

Plain Markdown. No scripts, no executable surface. Works in any harness that
loads Markdown skill instructions (Claude Code, OpenClaw, Codex, and others).

## Why a domain-specific version

Generic humanizers fix words. In this field that is the least of it.

**Language is a clinical concern.** Stigmatizing terminology measurably changes
how clinicians treat people and whether people seek care. "Addict", "clean",
"relapse", and "non-compliant" are not style choices. The skill enforces
person-first language as a rail that voice-matching cannot override, with the
one exception that matters: a person's own self-description and direct
quotations are never edited.

**42 CFR Part 2 is stricter than HIPAA**, and the part writers miss is that the
*existence* of an SUD treatment record is itself protected. A client story is a
disclosure. The skill refuses to invent patients or composites and flags real
ones that lack documented consent.

**Outcome claims carry real exposure.** "95% success rate" with no denominator,
cohort, or follow-up window is the most common deceptive claim in the industry.
Every figure keeps its qualifiers or gets cut.

**EKRA criminalizes some marketing arrangements.** Copy implying payment for
referrals to treatment facilities, recovery homes, or labs is federal criminal
exposure. The skill flags it rather than smoothing it, because making a
questionable arrangement sound better is the opposite of the job.

## The three passes

| Pass | What it does |
|---|---|
| 0. Fact lock | Inventory and freeze every clinical, regulatory, identity, and Part 2 protected claim. Nothing enters the rewrite that was not in the source. |
| 1. Surface tells | 33 word and sentence level patterns, plus the recovery-marketing vocabulary list. |
| 2. Structural tells | Shape-level fixes from the StoryScope feature table, translated for business writing. |

Then four rails that outrank every style rule: no claim escalation, no invented
person or story, non-stigmatizing language, and never soften a possible Part 2
or EKRA problem.

## The research behind Pass 2

The StoryScope study (arXiv:2604.03136, UMD and Google DeepMind) compared 10,272
human stories against 61,608 generated from the same prompts by five models.

- Narrative structure alone identifies AI text at **93.2% macro-F1**, with zero
  style features.
- Paying professionals to rewrite the *style* of AI text dropped detection by
  **1.6 points**, from 95.5% to 93.9%.

Surface style is the half that decays: newer models have already cut their em
dash habit. Structure is the durable fingerprint, so the skill audits the
outline separately from the sentences.

The most actionable finding inverts standard writing advice. **Explicit emotion
labels are 29% human vs 8% AI.** "Show, don't tell" has been absorbed so
completely by models that following it is now a tell. Name the feeling.

## Install

**Claude Code:**

```sh
mkdir -p ~/.claude/skills/humanizer-bh/references
cp SKILL.md ATTRIBUTION.md ~/.claude/skills/humanizer-bh/
cp references/*.md ~/.claude/skills/humanizer-bh/references/
```

**Any other harness:** copy the same files into whatever directory it loads
skills from. `INSTALL.md` has the agent-facing version, including how to wire it
as a standing rule so it fires without being asked.

To make it automatic in Claude Code, add a rule to `~/.claude/CLAUDE.md` telling
the agent to run the skill before delivering human-facing prose. The skill's
`description` field also triggers auto-invocation on its own.

## Files

```
SKILL.md                                  three passes, calibration, process
references/surface-tells.md               33 patterns, before/after, false positives
references/structural-tells.md            StoryScope findings, model fingerprints
references/behavioral-health-register.md  person-first language, Part 2, EKRA, rails
ATTRIBUTION.md                            sources, licenses, security audit
```

## Provenance

Rebuilt, not forked, from Wikipedia's "Signs of AI writing" (CC BY-SA),
[`blader/humanizer`](https://github.com/blader/humanizer) (MIT), and the
StoryScope paper. Both upstream repositories were audited for prompt injection,
exfiltration, and destructive commands before any content was used; findings
were clean. Detail and audit scope in `ATTRIBUTION.md`.

The behavioral health calibration, the person-first language standard, the
Pass 0 fact lock, and the Part 2 / EKRA / outcome-claim rails are original to
this build.

## A note on scope

This is a writing tool. It is not legal advice, not a compliance review, and not
a substitute for one. It is built to flag rather than resolve: when something
looks like a Part 2, EKRA, or unsubstantiated-claim problem, it says so and
leaves the text alone. Route those to the people whose job that is.

MIT licensed. Contributions welcome, particularly corrections to the language
table from people who work in the field.
