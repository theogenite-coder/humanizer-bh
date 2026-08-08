# Structural tells

Source: Russell, Rajendhran, Pham, Iyyer, Wieting (University of Maryland +
Google DeepMind), "StoryScope: Investigating idiosyncrasies in AI fiction",
arXiv:2604.03136. Code and data: github.com/jenna-russell/storyscope

## Why structure and not just words

The study compared 10,272 human short stories against 61,608 stories generated
from the same reverse-engineered prompts by five models.

| Result | Value |
|---|---|
| Human vs AI detection using narrative features only, zero style features | 93.2% macro-F1 |
| Using only the 30 core narrative features | 84.8% |
| Style-only features | 85.8% |
| Detection after professional stylistic rewriting of the AI text | 93.9%, down from 95.5% |
| Human mean rarity percentile vs AI | 0.71 vs 0.49 |
| Human-AI cluster distance vs AI-AI distance | 6.6 vs 4.3 |

The line that matters: **paying professionals to rewrite the style of AI text
dropped detection by 1.6 points.** Structure survived the edit. Meanwhile
surface style is actively decaying as a signal, since newer models have already
cut their em dash habit.

So: fixing words is necessary and insufficient. If the shape is unchanged, the
text is still identifiably generated, and by the more durable measure.

## The core features, translated for business and healthcare writing

Values are human vs AI. Scales are 1-5 means; percentages are prevalence.

### AI-elevated: thematic over-determination

| Feature | Human | AI | In your writing |
|---|---|---|---|
| Thematic explicitness and moralizing | 3.28 | 3.94 | The stated takeaway, the moral of the email |
| Moral/philosophical weighting | 3.26 | 3.68 | Framing an operational fact as a big question |
| Thematic unity | 4.41 | 4.74 | Every paragraph serving the thesis, no slack |
| Narrator explains the theme | 52% | 77% | "The takeaway here is…" closers |
| Dialogue as philosophical debate | 34% | 59% | Quotes used only to state your point |
| Vague implicit references | 50% | 72% | Alluding to things instead of naming them |

Fix: delete the closer that explains what the reader just read. Let one
paragraph exist because it is useful rather than because it advances the thesis.

### AI-elevated: sensory and embodied performance

| Feature | Human | AI | In your writing |
|---|---|---|---|
| Emotion via embodied metaphor | 38% | 81% | "My chest tightened" instead of "I was worried" |
| Setting as psychological mirror | 3.58 | 4.07 | Mood-matching scene-setting |
| Sensory density | 3.66 | 3.93 | Lush description as default |
| Olfactory detail | 57% | 82% | Texture filler |
| Depth of interior access | 3.67 | 3.93 | Constant inner-state narration |

**The counterpart human marker is the most actionable inversion in the whole
study: explicit emotion labels, 29% human vs 8% AI.** Standard writing advice
says show don't tell. Models have absorbed that advice completely, which is
exactly what makes it a tell. Name the feeling.

### AI-elevated: structural streamlining

| Feature | Human | AI | In your writing |
|---|---|---|---|
| Causal chain continuity | 3.92 | 4.20 | A→B→C with no gaps |
| Resolution via protagonist choice | 46% | 69% | "So I decided to…" |
| Resolution via internal understanding | 27% | 47% | "And I realized…" |
| No subplots | 57% | 79% | Single track, no tangents |
| Character intro via external description | 30% | 52% | Introducing people by describing them |
| Opening spatial grounding | 2.12 | 2.33 | Establishing-shot openers |
| Pre-threat character investment | 2.76 | 2.99 | Dutiful setup before the point |
| Spatial granularity | 2.27 | 2.53 | Over-specified scene-setting |

Fix: start in the middle. Let causality have gaps, because real ones do. Let an
outcome come from someone else's decision, or from nothing resolving.

### Human-elevated: what to add

| Feature | Human | AI | In your writing |
|---|---|---|---|
| Explicit named references | 47% | 24% | Real products, policies, places, dates, by name |
| Balanced explicit/implicit references | 37% | 16% | A mix of named and implied |
| Morally ambivalent protagonist | 59% | 38% | Unresolved mixed feelings, admitted tradeoffs |
| Thematically parallel subplots | 42% | 21% | A tangent that echoes without serving |
| Explicit emotion labels | 29% | 8% | Naming the feeling |
| Recontextualization after surprise | 3.28 | 2.95 | A detail that changes earlier material |
| Chronological discontinuity | 2.40 | 2.12 | Time jumps |
| Anachrony intensity | 2.58 | 2.31 | Flashback and flash-forward weight |
| Location variety | 1.34 | 1.08 | More distinct settings and examples |
| Dialogue-to-narration proportion | 2.95 | 2.70 | More quoted voice |
| Fourth-wall permeability | 0.67 | 0.39 | Acknowledging the text itself |

**Named specifics is the highest-value edit** and, for healthcare, also the
safest: every named specific must come from the source, so adding them is
constrained by Pass 0 rather than in tension with it.

## Model fingerprints

Useful when you know which model drafted the text, and as a reminder that
"AI voice" is really several distinct voices.

- **Claude** (most distinctive, 26 fingerprints): flat event escalation, low
  event-type diversity, epilogue and flash-forward endings, quiet endings,
  reverent stance toward convention, avoids dream sequences.
- **GPT** (11): gossip and rumor as mechanism, distant retrospective narration
  ("years later…"), ambiguous reconciliations, ensemble casts.
- **Gemini** (11): expanding social networks, primarily direct speech, siege and
  ordeal shapes, frequent flashbacks, tidiest endings, bleakest settings.
- **DeepSeek** (7): visible narrator, behavioral-cue emotions, front-loaded
  backstory.
- **Kimi** (3): in-action intros, in medias res; otherwise the generic center.
- **Human** (32): character intro through dialogue, single-focal perspective,
  back-loaded revelation, crossover ambition, visible withholding.

Since Claude is likely drafting the text you are editing: watch specifically for
flat escalation, tidy quiet endings, epilogue closers, and low variety of event
types. Those are your own fingerprints.

## The anti-checklist warning

The five models cluster tightly together in structural space. Human writing is
dispersed, not merely a broader version of the AI region: even the closest
human-AI centroid pair sits farther apart than the most distant AI-AI pair.
24.7% of human stories land in the rarest 10% of the corpus, against 7.1% of AI
stories. At the prompt level, the human version was the rarest of six 57.8% of
the time.

Applying these markers mechanically produces a new cluster, which is the same
problem wearing different clothes. **Rarity is the signal.** Make a deliberate
choice that fits this specific piece, then make a different one next time.

## Method worth stealing

1. **Outline first, audit the outline.** Comparing raw prose surfaced style
   features; comparing structured templates surfaced structural ones, and only 6
   of the top 20 overlapped. To audit structure, extract the shape and audit
   that.
2. **One dimension per pass.** Aspect-by-aspect checking achieved 95.4% feature
   coverage versus 68.4% for a single combined pass.

## Honest limits

- The corpus is fiction, roughly 5,000 words per story, from published authors.
  Transfer to short business and healthcare nonfiction is a reasoned inference,
  not a finding of the paper.
- Direct reader address is already standard in marketing copy, so that
  particular gap does not transfer at face value.
- Some features are fiction-only (dream sequences, focalization). Skip them.
- Regulated and instructional healthcare content legitimately requires
  explicitness and single-track clarity. Calibrate by genre; do not "add a
  subplot" to a patient dosing instruction.
