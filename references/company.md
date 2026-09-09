# Company profile — blocks, questions, output

Five files. Roughly 90 minutes of interview, about two hours once wiring and the proof step are counted. Quote the two hours. Write in the language being spoken; keep the filenames as given.

Be straight about the shape of this from the start: you are capturing one person's account of their organization. For an owner-run firm where that person genuinely holds the whole picture, that is close to complete. For anything larger, it is the leadership view — accurate about intent, thinner about how work actually happens two levels down. Say so at the start rather than letting it surface later, and note it in the output.

| Block | Minutes | File |
|---|---|---|
| 1. Identity and business | 20 | `company.md` |
| 2. People and decisions | 20 | `people.md` |
| 3. How work actually happens | 20 | `how-we-work.md` |
| 4. Priorities | 15 | `priorities.md` |
| 5. Rules for the assistant | 15 | `rules.md` |

---

## Block 1 — Identity and business

Aim for how this company describes itself internally, which is usually sharper and less varnished than the website.

- Lead with what research turned up, not with a blank question: "Your site leads on X and the register says Y — what's out of date?" Correcting is faster and more honest than composing.
- "If you had two minutes to tell a stranger what makes this company different, what would you say?"
- "Your published values say [list]. Which of those would people here recognize on a bad week?" The distance between the stated values and that answer is often the most useful thing in the block.
- "What do you sell, to whom, and why do they buy from you rather than someone else?"
- "Which type of customer is most profitable? Which one is the most work?"
- "What are you genuinely better at than most of your competitors? And where would you honestly say you're not strong?"
- "How did the company start, and what from back then still shapes how things are done?"

The profitable-versus-difficult question tends to produce the most candid material in the whole block, because it invites a real answer rather than a positioning statement.

**Before this block closes:** what the company does and for whom, headcount, at least two products or services each with a sentence on why people choose it, the most profitable and the most difficult customer type, an honest strength and an honest weakness, and at least three internal terms glossed.

### Output — `company.md`

```markdown
# [Company]

As of: [date]

[Company] is [what it is], founded [year], based in [place].
We [what we do] for [whom].

Size: [headcount], [structure]
Revenue: [approximate, if given] (as of [year])

## What we sell
1. [Product or service] — [one sentence: what, for whom, why it wins]
2. [Product or service] — [one sentence]

## Who buys
[Customer types. Which are most profitable, which are hardest, and why.]

## Where we stand
[How they see their market and competition, in their own framing.]

## What we're good at — and what we're not
Strong: [honest capability]
Not strong: [honest gap, and how it's handled today]

## Our language
| Term | What it means here |
|---|---|
| [internal term or abbreviation] | [gloss for an outsider] |

Last updated: [date]
```

The terminology table earns its place. Internal vocabulary is the fastest way for output to read as belonging to the company rather than to a generic model.

---

## Block 2 — People and decisions

Two things matter: who does what, and how decisions actually travel. The second is rarely the same as the org chart.

- "Walk me through who does what. Not titles — what each person actually handles."
- "For each of them: what do they explicitly not do?" Boundaries are as operational as duties and they are almost never volunteered. "Does not agree deadlines with clients directly" stops an assistant from drafting something that person would then have to walk back.
- "Which rules does each of them work to? Response times, thresholds, standing deadlines." Capture these word for word. "Nothing sits unanswered past 48 hours in business hours" is something an assistant can apply. "Responsive communication" is not.
- "Something urgent breaks. Who calls whom?"
- "Which decisions can be made without you? Which absolutely can't?"
- "If [key person] resigned tomorrow, what would nobody else know?"
- "Where does knowledge sit in one person's head?"

The resignation question locates single points of failure. People answer it readily and the answer usually surprises them.

**Before this block closes:** who does what in reality, at least one explicit boundary per key person, standing rules captured word for word, the decision thresholds with numbers on them, and at least one concentration of knowledge in a single head.

### Output — `people.md`

```markdown
# People and decisions

As of: [date]

## Structure
[How the company is organized. The real version.]

## Who does what
| Person | Role | Actually handles | Decides alone about |
|---|---|---|---|
| [name] | [role] | [reality, not job description] | [scope] |

## What each person does not do
- [Name] — [explicit boundary, in their words]

## Standing rules
- [Rule, verbatim. Response times, thresholds, recurring deadlines, alert windows.]

## How decisions travel
[Who is consulted, who is merely informed, what needs sign-off and at what threshold.]

## Where knowledge is concentrated
- [Person] — [what only they know]

Last updated: [date]
```

---

## Block 3 — How work actually happens

Ask for the real version, explicitly. People default to describing the intended process unless you tell them not to.

- "Take a typical job from first contact to invoice. How does it actually run — not how it's supposed to."
- "Where does it regularly get stuck?"
- "What does everybody here know that's written down nowhere?"
- "Is there anything you have to be careful how you raise?"
- "If you want to know how last week went, where do you look, and how long does it take to find out?"
- "Which systems hold your data — mail, CRM, invoicing, spreadsheets?" Ask even though you cannot read them. The list belongs in the file as a named gap: it is the sharpest available map of what this profile does not know.

The unwritten-rules question is the one worth waiting through a pause for. Silence there usually means they are deciding how candid to be, and what follows is often the most useful thing in the session.

**Before this block closes:** one core process end to end as it actually runs, at least two recurring bottlenecks, at least two unwritten rules, and the systems with a note on which data in each is trustworthy.

### Output — `how-we-work.md`

```markdown
# How we work

As of: [date]

## Core process: [name]
What: [one sentence]
Who: [people involved]
How often: [frequency]

Steps as they actually run:
1. [step] — [who, how]
2. [step] — [who, how]

Where it sticks:
- [recurring bottleneck and why]

## Unwritten rules
- [What everyone knows and nobody wrote down]

## Systems
| System | Used for | Trustworthy? |
|---|---|---|
| [system] | [what] | [what's reliable, what isn't] |

## Sensitive ground
[Topics that need care. Keep it factual and non-gossipy — this exists so the assistant doesn't blunder, not to record grievances.]

Last updated: [date]
```

---

## Block 4 — Priorities

Same discipline as the person version: dates on everything, one top priority, no wish lists.

- "What are the two or three things that have to happen in the next twelve months?"
- "What has to be true for that to work?"
- "Which deadlines are fixed?"
- "What's running right now?"

The assumptions question is worth asking. A strategy is a bet, and knowing what the bet rests on tells an assistant which developments actually matter to flag.

**Before this block closes:** one top priority, two or three things that have to happen, at least one assumption the plan rests on, and a date on every item. Relative dates get converted in the room.

### Output — `priorities.md`

```markdown
# Priorities

Review monthly. Stale priorities make answers worse, not neutral.

As of: [date] · Next review: [date]

## Top priority
[One thing.]

## Next twelve months
1. [What has to happen] — [why]
2. [What has to happen] — [why]

## What has to be true
- [Assumption the plan rests on]

## Fixed dates
| What | By when | Status |
|---|---|---|
| [item] | [date] | [status] |

## Live projects
| Project | Lead | Status |
|---|---|---|
| [name] | [who] | [status] |

Last updated: [date]
```

---

## Block 5 — Rules for the assistant

This is the system prompt. Short, concrete, and mostly about what not to do.

- "What language and which conventions — currency, date format, how you address people?"
- "Show me a piece of writing that sounds right for this company — a client mail, a proposal intro, anything." Read back what you see in it and check. This is the closest company mode gets to voice, and without it every draft reads like a competent stranger.
- "What should it never do on its own?"
- "What does bad output look like to you?"
- "Where would a confident wrong answer actually cause damage?"

That last question sets the boundaries that matter. Get a real example.

**Before this block closes:** language and conventions, at least two dos, at least two don'ts, and one concrete example of where a confident wrong answer would actually cause damage.

### Output — `rules.md`

```markdown
# Rules

## Basics
Language: [which, and which variant]
Tone: [register — with one real sentence from their own writing as the anchor]

## How we write
- [What the sample showed: sentence length, how mails open, assert or explain]
- [Literal phrases to avoid]

Company-level voice only. Individual voice lives in per-person style.md files —
run Short mode per person if tone is the real complaint.
Currency: [always X]
Dates: [format]
Address: [formal / informal]

## Read first
Always: rules.md, company.md
On demand: people.md, how-we-work.md, priorities.md
(Single source for this split: references/wiring.md)

## Do
- [Company-specific expectations]
- Say when you don't know something. A gap is fine, a confident guess is not.

## Don't
- [Never invent numbers, names, or dates]
- [Never mix confidential material into anything external]
- [Company-specific limits]

## Markers in these files
`[OPEN: ...]` — not captured. Ask rather than assuming.
`[UNVERIFIED: ...]` — inferred, never confirmed. Do not treat as fact.
`[est]` — an estimate, not a measured figure.
`[web: ...]` — found in research and never confirmed by a person.

## Storage
Stored at [location]; may be loaded in [which tools].
[Note any part held back as a sensitive annex.]

## What this profile doesn't know
Captured on [date] from a single account by [role]. It reflects the leadership view.
Not covered: how work runs day to day two levels down, where documented process
and reality diverge, and anything that only shows up in observation rather than
description. Treat as a strong starting point, not a complete picture.

Last updated: [date]
```

Keep that closing section in the file. It sets the right expectations for anyone using the profile later, and it is honest about what a single-narrator capture can and cannot deliver.
