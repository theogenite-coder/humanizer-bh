# Attribution

This skill was rebuilt from four public sources after a security audit of each.
It is not a fork or a copy; the pattern set and findings were re-derived and
rewritten, and the healthcare layer is original.

## Sources

**Wikipedia, "Signs of AI writing"**
WikiProject AI Cleanup. https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
License: CC BY-SA 4.0. The surface pattern taxonomy originates here, drawn from
observation of thousands of instances of AI text on Wikipedia.

**`blader/humanizer`**
https://github.com/blader/humanizer — MIT License, version 2.9.1 at time of
audit. Contributed the skill packaging convention, the draft → audit → final
loop, the invocation modes, and the false-positive discipline.

**StoryScope**
Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer (University of
Maryland, College Park), John Wieting (Google DeepMind). "StoryScope:
Investigating idiosyncrasies in AI fiction." arXiv:2604.03136.
Code and data: https://github.com/jenna-russell/storyscope
Contributed the entire structural pass: the 30 core narrative features, the
detection numbers, the model fingerprints, and the rarity argument.

**`NulightJens/humanizer-stack`**
https://github.com/NulightJens/humanizer-stack — the two-pass framing (surface
plus structural) and the content translation of the StoryScope feature table.
**Mary Kole, "After editing two AI-assisted manuscripts, I rewrote my client
agreement"**
https://janefriedman.com/after-editing-two-ai-assisted-manuscripts-i-rewrote-my-client-agreement/
A practising developmental editor's account of two AI-assisted novels she
accepted without disclosure. Contributed two things: the **uneven-quality
tell** (her "clean … smooth … also soulless" — uniform competence across a long
document is itself the signal) and the **stop rule** (she found herself making
"hundreds of creative decisions" that were the author's, which is authorship,
not editing).

NOT ADOPTED, deliberately. The article's other half is a set of contract
remedies — a 50% surcharge on disclosed AI use, a clause permitting AI-detector
testing, and termination rights on undisclosed AI content. This skill takes
none of them, and takes the opposite position on detectors (see the
false-positive list in PASS 1). Two reasons. First, a surcharge triggered by
disclosure prices honesty and rewards concealment, which defeats the disclosure
it is meant to secure. Second, the article never establishes how the AI use was
identified — it says the client "didn't disclose" and that the prose read as
soulless, with no account of confrontation or admission — so the causal claim
rests on the same inference the detector clause concedes is unreliable. The
craft observations survive that gap. The contractual machinery does not.

## Original to this build

- **Pass 0, the fact lock.** Nothing in the upstream sources protects clinical,
  regulatory, or Part 2 protected claims before style editing begins. In this
  domain that ordering is the difference between an edit and a disclosure.
- **The person-first language standard**, enforced as a rail that voice-matching
  cannot override, with quotations and self-descriptions exempted.
- **Behavioral health and SUD register** (`references/behavioral-health-register.md`):
  the person-first non-stigmatizing language table, the recovery-marketing
  vocabulary list, outcome-claim rules, 42 CFR Part 2 writing rules, EKRA
  referral-language rules, clinician-email norms, patient and family reading
  level rules, the protected-hedge list, and the flagging format.
- **Audience calibration** across clinician, patient and family, payer and
  state, and internal registers.
- Genre caveats on applying fiction-derived structural findings to regulated
  clinical content.

## Security audit, 2026-08-07

Both GitHub repositories were audited before any content was used. Scope:
`SKILL.md`, `README.md`, `AGENTS.md`, `.claude-plugin/plugin.json`,
`agents/openai.yaml`, `scripts/validate-package.py`, `install.sh`,
`scripts/copy_scan.py`, `scripts/structural_scan.py`.

Findings: clean.

- No prompt injection. No instructions to ignore prior context, alter system
  behavior, change settings, or modify approval and allowlist configuration.
  (One regex hit on the word "overrides" resolved to a writing rule about em
  dashes.)
- No exfiltration. No network calls, no credential or environment access, no
  reads of `~/.ssh`, `~/.aws`, or `.env`.
- No destructive commands. No `rm -rf`, no `sudo`, no privilege escalation.
- `scripts/validate-package.py` is a dependency-free local validator using only
  `json`, `re`, and `pathlib`. No `subprocess`, `eval`, `exec`, or sockets.
- `install.sh` (humanizer-stack) is a well-behaved symlink installer: `set -euo
  pipefail`, refuses to overwrite without `--force`, and backs up any existing
  install first.
- Licenses verified: MIT on both repositories, CC BY-SA on the Wikipedia source.
- All cited sources verified to exist: arXiv:2604.03136 resolves to the named
  paper, `jenna-russell/storyscope` is the authors' code release, and the
  Wikipedia page exists under WikiProject AI Cleanup.

The upstream code was audited but is not executed by this skill. This build is
plain Markdown with no scripts, so there is no executable surface to review.
