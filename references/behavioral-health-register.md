# Behavioral health and SUD register: language, tells, and rails

The generic AI-writing pattern lists were built on encyclopedia text and fiction.
Substance use disorder and behavioral health writing has its own dialect of slop,
its own legal exposure, and a language standard that most style guides do not
cover at all.

Three things make this domain different from general healthcare writing:

1. **Words cause harm here.** Stigmatizing language measurably changes how
   clinicians treat people and whether people seek care. Getting terminology
   right is a clinical concern, not a preference.
2. **42 CFR Part 2 is stricter than HIPAA.** SUD treatment records carry
   consent and re-disclosure rules that most healthcare marketers have never
   read.
3. **EKRA criminalizes some marketing arrangements.** Copy that promises or
   implies payment for referrals to treatment facilities, recovery homes, or
   labs is a federal criminal exposure, not a policy violation.

---

## Person-first, non-stigmatizing language

This is the highest-value edit in the domain. Fix these before anything else.

| Do not write | Write instead |
|---|---|
| addict, abuser, junkie, druggie, alcoholic | person with a substance use disorder, person with opioid use disorder |
| substance abuse | substance use, substance use disorder |
| drug habit | substance use disorder |
| clean, dirty (of a person or a test) | in remission, not currently using; test was positive/negative for |
| clean time | time in recovery |
| relapse | return to use, recurrence of use |
| former addict, reformed addict | person in recovery |
| addicted baby, born addicted | newborn with neonatal opioid withdrawal syndrome (NOWS); prenatally exposed |
| non-compliant, refused treatment | did not take, chose not to, not in agreement with the plan |
| failed treatment, failed a drug test | treatment did not work for them; tested positive |
| medication-assisted treatment (MAT) | medication for opioid use disorder (MOUD); medications for addiction treatment |
| rehab (clinical contexts) | treatment, residential treatment |
| committed suicide | died by suicide |
| successful/unsuccessful suicide | suicide attempt; suicide death |
| mental illness sufferer, the mentally ill | person with a mental health condition |
| psycho, crazy, insane | (never in professional copy) |
| homeless person | person experiencing homelessness |

Two nuances worth knowing so you do not over-correct:

- **"Substance abuse" persists in statutory and organizational names** (SAMHSA,
  some state agency titles, older statute text). Keep those verbatim as proper
  nouns; fix it in the surrounding prose.
- **"MAT" still appears in payer policies and program names.** Quote the policy
  term as written, use MOUD in your own sentences.
- **Some people in recovery self-identify as "an alcoholic" or "an addict"**,
  particularly in twelve-step contexts. Never edit someone's self-description or
  a direct quotation. This rule governs your writing about people, not theirs
  about themselves.

---

## The behavioral health AI vocabulary

These appear constantly in generated SUD and mental health copy and almost never
in a clinician's writing. A cluster of them is a confession.

**Recovery-marketing sentimentality:** journey to recovery, take the first step,
you are not alone, break free from addiction, reclaim your life, a new
beginning, hope starts here, road to recovery, turn your life around, find
yourself again, brighter tomorrow, freedom from addiction, the life you deserve

**Facility puffery:** serene setting, tranquil campus, world-class amenities,
luxury accommodations, holistic healing, mind body and spirit, personalized
treatment plans (as decoration), state-of-the-art facility, compassionate care
team, evidence-based approach (unnamed)

**Operational filler:** seamless intake, streamlined referral process, warm
handoff (unless describing an actual protocol), whole-person care, continuum of
care, wraparound services, meeting clients where they are, integrated care model

**Fake evidence register:** proven success rates, studies show, clinically
proven, our unique approach, industry-leading outcomes. Every one of these
without a named source is both an AI tell and, in this field, a regulatory
problem.

---

## Outcome claims: the hard line

Success-rate claims in SUD treatment marketing are heavily scrutinized and
frequently unsubstantiated. Treat every one as a protected fact.

- **Never write a success rate, completion rate, or sobriety percentage that is
  not in the source with a defined denominator and follow-up window.** "95%
  success rate" with no definition of success, no cohort, and no timeframe is
  the single most common deceptive claim in this industry.
- **Never imply a cure.** Substance use disorder is a chronic condition;
  "cured", "permanent solution", and "guaranteed sobriety" are false claims.
- **Never imply that treatment prevents overdose death.** Naloxone reverses
  opioid overdose; treatment reduces risk. Those are different statements.
- If the source gives a real figure, carry its qualifiers with it: what was
  measured, in whom, over how long, and who measured it.

---

## 42 CFR Part 2 (this is not HIPAA, and it is stricter)

Federal confidentiality rules for records from federally-assisted SUD treatment
programs. What a writer needs to hold onto:

- **Patient consent is required for most disclosures**, including many that
  HIPAA would permit for treatment, payment, or operations.
- **Re-disclosure is prohibited** without further consent, and disclosures must
  carry the required notice against re-disclosure.
- **The existence of the record is itself protected.** That someone is a patient
  at an SUD program is protected information. This is the part marketers miss.
- The 2024 final rule aligned parts of Part 2 with HIPAA, but the consent
  architecture remains distinct. Do not write copy that describes SUD records as
  though HIPAA authorization is sufficient.

Writing rules that follow from it:

1. **Never write a patient testimonial, case study, or "client story" from
   source material unless the source explicitly documents consent for that use.**
   Flag it instead. A story that identifies someone as an SUD patient is the
   protected fact.
2. **Never invent a composite patient**, even labeled as illustrative, in
   material that could read as a real client. If the user wants an illustrative
   scenario, it must be labeled clearly and contain no real details.
3. **Do not describe data-sharing capabilities loosely.** "Integrates with your
   EHR so the whole care team sees the full picture" may describe an unlawful
   disclosure. Say what actually flows, with consent language intact.
4. **Photographs, initials, ages, towns, and admission dates can be identifying
   in combination.** If the source contains them, flag rather than polish.

---

## EKRA and referral language

The Eliminating Kickbacks in Recovery Act (2018) criminalizes soliciting or
paying remuneration for referrals to recovery homes, clinical treatment
facilities, and laboratories. It applies to all payers, not just federal ones.

Never write copy that:

- Offers or implies payment, bonuses, or per-head compensation for referrals
- Describes a "partner program" in terms of volume of patients sent
- Promises free travel, lodging, or waived fees contingent on admission
- Frames a marketing arrangement as compensation per admission

If source material describes an arrangement in those terms, **do not smooth the
language.** Flag it. Making a questionable arrangement sound better is the
opposite of the job.

---

## What a real provider-to-provider email looks like

Behavioral health clinicians and program directors triage email fast. What gets
a message deleted:

- An opening line about the opioid crisis
- Any sentence about journeys, first steps, or reclaiming lives
- Adjectives about your own program
- A benefit list before a reason for writing
- Anything that reads like it was written for a patient audience

What survives:

- Who you are and why you wrote to this specific person
- The concrete clinical or operational fact: a level of care, a wait time, an
  admission criterion, an insurance change, a date
- What you want them to do
- A real name and a way to reply

### Before and after

**Before (generated):**

> In today's rapidly evolving behavioral health landscape, access to quality
> addiction treatment remains a significant challenge. Our comprehensive program
> empowers individuals to break free from addiction and reclaim their lives
> through a holistic, evidence-based approach in a serene setting. Studies show
> our clients achieve lasting recovery. Together, we can transform outcomes for
> those who need it most.

Tells: landscape opener, "remains a significant challenge", comprehensive/
empowers/holistic/serene, stigmatizing framing ("break free"), unnamed
"evidence-based", unsourced outcome claim, uplift closer, zero facts, and it is
written at a patient audience while being sent to a clinician.

**After:**

> We opened eight ASAM 3.5 residential beds in the Fairview program on
> October 1, and we are taking referrals for adults with co-occurring PTSD.
> Current wait is under a week for commercial and Medicaid.
>
> We also start buprenorphine on site rather than referring out after
> stabilization, which was the gap you mentioned at the regional meeting.
>
> If it is useful, I can send the admission criteria and the direct intake
> number. Otherwise, no need to reply.
>
> — Ray Okonjo, LCSW, Fairview Behavioral Health

What changed: named level of care, real date, real capacity, a named population,
a real wait time, a specific clinical capability, an ask, a person with
credentials. Every one of those facts must come from the source; if the wait
time is not documented, cut it or mark `[NEEDS: current wait time]`.

---

## Patient and family-facing rules

People read this material in crisis, often on a phone, often for someone else.

- Plain language, roughly 6th to 8th grade. Short sentences.
- **Lead with what to do right now**, not with who you are. If someone is
  looking for help at 2am, the phone number goes first.
- Never imply guaranteed outcomes. "Treatment can help" and "treatment will fix
  this" are different claims.
- Do not use fear, shame, or rock-bottom framing as motivation. It suppresses
  help-seeking.
- Do not use hardship imagery or invented client stories as a hook.
- Say what will actually happen at intake: who they will talk to, what will be
  asked, what it costs, how long it takes, what happens to their information.
- Name the confidentiality protection plainly, because it is often the reason
  someone does not call: their employer and family cannot be told without
  written permission.
- Include crisis resources where relevant: **988 Suicide and Crisis Lifeline**
  (call or text 988). Never present a program's intake line as a crisis line
  unless it is staffed as one.
- For overdose material, name naloxone and how to get it.

---

## The rails (these outrank every style rule)

1. **No claim escalation.** "May reduce" never becomes "reduces." "Can help"
   never becomes "will help." Outcome figures keep their denominator, cohort,
   and timeframe.
2. **No invented person, story, quote, or composite.** Ever. Under Part 2, the
   fact that someone is a patient is itself protected.
3. **Non-stigmatizing language is not optional**, and it does not get overridden
   by voice-matching. The one exception is a direct quotation or someone's
   self-description, which stays verbatim.
4. **Never soften a possible EKRA or Part 2 problem in the source.** Flag it.

## Hedges that are load-bearing (never trim as "excessive hedging")

- may / can (versus will) in any outcome or efficacy statement
- for some people, in clinical studies, compared to
- is indicated for, is approved for (scope limiters)
- talk to your doctor, consult your care team
- coverage varies by plan, subject to plan criteria, as of [date]
- individual results vary
- with your written consent, with a signed release

Cutting one of these is not tightening. It is changing a claim, and in this
domain sometimes a legal one.

## Flagging format

```
FLAGGED
- "95% of our clients stay sober" — no denominator, cohort, or follow-up window
  in source. Cite fully or cut.
- Paragraph 2 is a client story with identifying detail (age, town, employer).
  Part 2 consent not documented in source. Confirm written consent or remove.
- "We pay $500 per successful placement" — possible EKRA exposure. Not rewritten.
  Legal review before any use.
- "cured" in the headline — SUD is a chronic condition; this is a false claim.
```
