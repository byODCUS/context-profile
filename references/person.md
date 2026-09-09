# Person profile — blocks, questions, output

Write in whatever language the person is speaking; translate the headings, keep the filenames as given. Record the interview date and put it in every file — undated files get trusted long past their shelf life.

| Block | Min | File | In Short mode? |
|---|---|---|---|
| 0. Company basics | 5 | `company.md` | yes |
| 1. Style | 15 | `style.md` | yes |
| 2. Role | 15 | `role.md` | no |
| 3. Team | 10 | `team.md` | no |
| 4. Priorities | 10 | `priorities.md` | no |
| — | 5 | `rules.md` | yes — written last, after wiring |

**Style comes second on purpose.** It has the fastest payback and it is what most people came for. Delivering it early means that if the session ends after thirty minutes — and plenty will — the person still has something that works.

`rules.md` is assembled at the very end, **after** the wiring step, from what the other blocks already produced plus the decisions wiring settles: which files load always, where the set is stored, which tools may load it. It is not a separate interview. Written before wiring it ships with blanks in the sections that matter.

---

## Block 0 — Company basics

If a company profile already exists, read it and skip this block.

Otherwise five minutes, before anything else. Almost everything the assistant writes is aimed at someone inside or outside this specific company, so the role file has nothing to sit on without it.

- "What does the company do, and for whom?"
- "Roughly how many people?"
- "What do you sell, and why do people choose you over the alternative?"
- "Which words do you use internally that an outsider wouldn't follow?"
- "What language do you work in, and how formally do you address people?"

**Before this block closes:** what the company does, who buys, rough headcount, three or more internal terms glossed, working language and formality.

If the person cannot answer these — it happens with a new hire, or someone far from the commercial side — write what they know, mark the rest `[OPEN: ...]`, and say plainly the profile stays thin until someone fills it. Never assemble a company description out of fragments: everything downstream inherits it.

### Output — `company.md`

```markdown
# [Company]

Interviewed: [date]

[Company] is [what it is], based in [place].
We [what we do] for [whom]. Roughly [n] people.

## What we sell
- [Offering] — [why people choose it]

## Our language
| Term | What it means here |
|---|---|
| [internal term] | [gloss for an outsider] |

Working language: [language]. [Formality convention.]
```

---

## Block 1 — Style

The block with the fastest payback, and the one people answer best when reacting to something concrete rather than describing themselves.

- "How do you spot AI writing? What gives it away?"
- "Which phrases do you never want to see again?"
- "What consistently annoys you about drafts people send you?"
- "Do you want the headline first or the reasoning first?"
- "Do you plan things out or work them out as you go? Give me a recent example."
- "When do you decide — at seventy percent of the information, or when it's solid?"
- "Show me something you wrote that you were happy with."

Get the don'ts as literal phrases. "Not too formal" is unusable; "never open with 'I hope this email finds you well'" is directly actionable.

**Do not close this block with only don'ts.** It is the most common failure and it is quiet. Irritation is specific so the don'ts come easily; the dos need a real example. A file of pure prohibition teaches an assistant what to avoid and nothing about what to aim at, so the output turns careful and colourless and the person concludes the profile did not work.

You need one piece of their actual writing. If the first ask does not land, do not repeat it — switch:

1. Ask them to paste the last message they sent that they were happy with. Lower effort than "find me an example."
2. If they cannot or will not dig, write two short versions of the same paragraph in different registers and ask which is closer, then a third based on the answer. Reaction beats introspection and takes ninety seconds.

Then read back what you see — sentence length, how they open, whether they explain or assert, where they get blunt — and check it: "is that right?" People cannot describe their own register cold, but they correct a description of it instantly.

**Before this block closes:** how they work and decide, format preferences, internal and external tone, three or more literal don't-phrases quoted exactly, and two or more dos grounded in something they actually wrote or chose between.

### Output — `style.md`

```markdown
# Style — [Name]

Interviewed: [date]

## How I work
Approach: [planned / iterative / depends — with an example]
Detail: [headline first / everything up front]
Deciding: [at 70% / when solid / who I check with]

## Format
- Length: [e.g. never more than one screen unless asked]
- Structure: [bullets / prose / tables — and when each]
- Opening: [e.g. answer first, reasoning after]
- Numbers: [format, currency, rounding]

## Tone
Internal: [register, with an example sentence]
External: [register, with an example sentence]
Language: [which language, when]

## Do
- [Grounded in their actual writing]
- [Grounded in their actual writing]

## Don't
- [Literal phrases, quoted]

## What reliably annoys me
- [Specific]
```

**Weak versus usable.** The difference is not length, it is whether a stranger could act on it.

> **Weak:** "I communicate openly and value efficiency."
>
> **Usable:** "Short mails. No small-talk opener — the question goes in the first two lines. I don't use bullet lists with clients, they read as impersonal. Never 'we are pleased to inform you'. If something's unclear, ask me instead of guessing well."

The first describes nobody. The second changes every draft written from it.

---

## Block 2 — Role

What this person actually does, which is a different document from what they are formally responsible for.

- "Walk me through yesterday, morning to evening."
- "What are you paid for? What would break if your role vanished?"
- "What do people assume you own that you actually don't?"
- "Which tasks come back every week or month? Roughly how long does each take?"
- "Which tools do you spend real time in, and what for?"
- "Where do you regularly wait on others? Where do others wait on you?"
- "If you could press one button and have one thing about your job happen by itself, what would it be?"
- "Which systems hold your data — mail, CRM, invoicing, spreadsheets?" Ask this even though you cannot read them. The answer belongs in the file as a named gap, because it is the clearest map of what this profile does not know.

**The calendar shortcut.** Offer to work from four weeks of calendar and inbox rather than memory. Self-estimates skew in a consistent direction: visible work gets overweighted, interrupt-driven work disappears. If exporting turns into a hunt through settings, drop it and move on rather than losing five minutes.

**Then add the hours up — gently.** Total the recurring tasks and compare to their week. It rarely reconciles. Do not present this as a discrepancy to explain; that lands as an accusation about their own timesheet and it is the fastest way to turn a cooperative person cold. Frame it as your own gap:

> "That's about fifteen hours I've got written down. What's in the rest of the week that we haven't talked about?"

What surfaces is the work nobody counts as work — interruptions, approvals, reviewing other people's drafts, being the person others ask. That is usually where an assistant helps most, and no question that asks someone to list their responsibilities will ever find it.

**Before this block closes:** the one-sentence mission, three or more things they own, one or more things they explicitly do not own, five or more recurring tasks with a time figure each (mark estimates `[est]`), tools with what each is used for, three time sinks, and the systems list.

### Output — `role.md`

```markdown
# Role — [Name]

Company context: [relative path to company.md]
Interviewed: [date]

## What I'm here for
[One sentence. What would break without this role.]

Title: [formal title] · With the company since: [year]

## What I own
- [Area — including what they decide alone]

What people assume I own but I don't:
- [Boundary]

## Recurring work
| Task | Rhythm | Time | For whom |
|---|---|---|---|
| [task] | [weekly/monthly] | [hours, `[est]` if estimated] | [who receives it] |

## Tools
| Tool | What I use it for |
|---|---|
| [tool] | [specific use, not "communication"] |

## Where my time goes that it shouldn't
- [What takes too long, and why]

## Systems that hold data this profile can't see
- [System] — [what lives in it]
```

---

## Block 3 — Team

The valuable output is not a list of names. It is the triggers: the conditions under which someone must be brought in.

- "Who reports to you, and who do you report to?"
- "Something urgent breaks. Who calls whom? Who gets told afterwards but isn't asked?"
- "Which decisions can you not make alone? At what threshold?"
- "Who outside the company do you deal with regularly, and what should someone know before writing to them?"
- "What goes by email here, what by chat, and what only ever happens in person?"

The consulted-versus-merely-informed distinction is real everywhere and written down almost nowhere.

**Before this block closes:** reporting lines both ways, two or more internal stakeholders each with a concrete trigger rather than just a name, one or more external parties or an explicit "none", channel conventions.

### Output — `team.md`

```markdown
# Team and stakeholders — [Name]

Interviewed: [date]

Reports to: [name, role]
Direct reports: [number] — [names]
Stand-in: [name, and what they can and cannot do]

## Internal stakeholders
| Person | Role | When I have to involve them |
|---|---|---|
| [name] | [role] | [concrete trigger — threshold, topic, stage] |

## External
| Who | Relationship | What to know before engaging |
|---|---|---|
| [name] | [customer/supplier/partner] | [what matters] |

## Channels
| Channel | Used for | Convention |
|---|---|---|
| [channel] | [what] | [response time, what never goes here] |
```

---

## Block 4 — Priorities

The shortest block and the fastest to rot. Everything needs a date or it becomes actively misleading.

- "What are the two or three things that have to happen in the next twelve months?"
- "When the week gets compressed, what wins?"
- "Which dates are fixed, and what happens if one slips?"
- "How is your quarter measured?"
- "What's running right now, and what's your role in each?"

Ask for one top priority. If the answer is a list, say the file needs a single one and ask which wins — that is the one push, not the start of a negotiation. If they genuinely cannot choose, record the list and mark it `[OPEN: no single top priority named]`, which is itself useful information about how the role is run.

**Before this block closes:** exactly one top priority, three to five focus areas, a date or timeframe on every item, how the quarter is measured. "In a few weeks" is not a date — convert it in the room, because nobody can reconstruct it later.

### Output — `priorities.md`

```markdown
# Priorities — [Name]

Review monthly. A stale priorities file makes answers worse, not neutral.

Interviewed: [date] · Next review: [date]

## Top priority right now
[One thing.]

## Focus areas
1. [Area] — [why now]

## Fixed dates
| What | By when | Status |
|---|---|---|
| [item] | [date] | [open / in progress / at risk] |

## This quarter
- [Goal — and how it's measured]

## Live projects
| Project | My role | Status |
|---|---|---|
| [name] | [lead / involved / sponsor] | [status] |
```

---

## Closing file — `rules.md`

Assembled from what the blocks already gave you. Do not run a separate interview; confirm it and adjust.

```markdown
# Rules

## Basics
Language: [from Block 0] · Formality: [from Block 0]
Currency: [always X] · Dates: [format]

## Read first
Always: rules.md, company.md, style.md
On demand: role.md, team.md, priorities.md
(Full profile only. In Short mode there are no on-demand files — list the three
that exist as always-loaded and delete this line. Single source for the split:
references/wiring.md. Use real relative paths if company.md lives elsewhere.)

## Do
- [From style.md]
- Say when you don't know something. A gap is fine, a confident guess is not.

## Don't
- [From style.md, literal phrases]
- Never invent numbers, names, or dates.

## Markers in these files
`[OPEN: ...]` — not captured. Ask rather than assuming.
`[UNVERIFIED: ...]` — inferred, never confirmed. Do not treat as fact.
`[est]` — an estimate, not a measured figure.
`[web: ...]` — found in research and never confirmed by a person.

## What this profile doesn't know
Captured [date] from one person's account. Not covered: anything living in the
systems listed in role.md, how colleagues would describe the same work, and
anything that has changed since the date above.

## Storage
This file set is stored at [location] and may be loaded in [which tools].
[Note any part held back as a sensitive annex.]
```
