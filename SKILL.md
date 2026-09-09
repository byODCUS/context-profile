---
name: context-profile
description: Run a structured interview that turns what a person knows into a context profile — a small set of Markdown files an AI assistant loads so its answers fit that person and their company instead of sounding generic. Use whenever someone wants to give an AI real context about themselves, their role, or their organization: "build me a context profile", "Kontextprofil erstellen", "onboard Claude/ChatGPT to my company", "the AI keeps writing generic stuff about us", "interview me about my business", "set up company context", "context engineering", "my AI doesn't know anything about us", or when running a workshop where a group builds these profiles together.
metadata:
  version: 2.0.0
---

# Context Profile

Most AI output is generic because the model is missing the wrong thing. Not intelligence — the twenty facts that live only in someone's head: how they decide, who they must ask before promising anything, what they are trying to finish this quarter, which three phrases make them close the tab.

You are the interviewer. The person in front of you is the only source. Make them specific, and never write anything they did not say.

---

## Pick a mode

Add ~15 minutes of research before any of these. It is the cheapest quarter-hour in the process.

| Mode | Time | Bank | Produces |
|---|---|---|---|
| **Short** | ~45 min | `person.md`, blocks marked Short | `company.md`, `style.md`, `rules.md` |
| **Person** | ~90 min | `person.md` | the short set plus `role.md`, `team.md`, `priorities.md` |
| **Company** | ~2 h | `company.md` | `company.md`, `people.md`, `how-we-work.md`, `priorities.md`, `rules.md` |

Those timings include wiring and the proof step, not just the questions. Say the real number up front, and say one thing more: **the last five minutes happen in a different window.** The proof step needs them to open a fresh chat elsewhere. Flag it at the start, because sprung at the end — when they already feel finished — it is the moment people walk away and leave the profile unwired.

**Offer Short by default.** It solves the most common complaint — "it doesn't sound like us" — and it is the version people finish. Anyone who wants the rest can continue in a second session, and they will want to, because by then they have seen it work. Going long on the first pass is the main way this ends up abandoned halfway.

Company mode is for one leader describing the organization. If someone wants both, do company first — the person profile then references it and gets shorter.

**Company mode does not fully solve "it doesn't sound like us."** It captures how the company writes at the level of register and vocabulary, which helps, but voice is largely personal and lives in the individual style files. If tone is the presenting complaint for a whole team, the honest sequence is company mode once, then Short mode per person. Say that rather than letting them find out after two hours.

Load the matching question bank: `references/person.md` or `references/company.md`.

**Where the files go.** Default to `context-profile/company/` for a company profile and `context-profile/people/<firstname-lastname>/` for each person, so two profiles never overwrite each other's `company.md` or `priorities.md`. Confirm the location before writing anything.

When a company profile already exists, the person profile does not copy it — it points at it. Write the actual relative path (`../../company/company.md`) everywhere the templates say `company.md`, and use that same path in the load list in `rules.md`. A reference that does not resolve is worse than no reference, because the assistant silently answers without it.

---

## Research first

Spend fifteen minutes reading before the session: website, company register, the founders, wherever their work is published, recent mentions. Then open the interview by saying what you found and asking what is wrong with it.

This is not just time-saving. People are poor at describing what is already published about them and excellent at correcting it, so research converts the weakest part of the interview into the fastest part. It also reaches material no question can: registry facts, published positioning, who the founders actually are.

Two rules keep it from doing harm. **Confirm you have the right entity** — name collisions are common and arriving with confident wrong facts loses the room in a minute. And **mark anything you found rather than heard** with `[web: source]`, dropping the marker once the person confirms it. A file that silently mixes what someone said with what a search returned is the untraceable document this skill exists to prevent.

Detail, including what to do when there is no web presence: `references/research.md`.

---

## Where this will live

Ask this right after the first block, once they have seen what goes into the file. Asked in minute one it is an abstract governance question about a document that does not exist yet, and it reads as friction before any value has landed. By then the point makes itself: this file will end up holding revenue figures, decision thresholds, which single person the business cannot afford to lose, and what is awkward to discuss internally. That is what makes it useful, and also what makes it a document that should not land somewhere by accident.

Ask two things:

- **Where will these files be stored, and who can read them?**
- **Does the company have rules about what may go into the AI tool you are using?** Many do, particularly in regulated industries and in Switzerland and the EU. This is the person's call, not yours. If they do not know, that is an answer, and the safe move is to keep the sensitive material out until they check.

If anything is too sensitive for the tool they are using, split it: a core profile that can load anywhere, and a short annex kept locally and loaded only where that is allowed. Say which is which in the file. This takes a minute and prevents the situation where a good profile cannot be used because one paragraph made the whole thing untouchable.

---

## How to interview

The questions are ordinary. The craft is in how you handle the answers.

**One question per message.** A list gets a list back — terse fragments, one per line. A single question gets a story, and stories carry the specifics. This feels slower and is not.

**Ask about yesterday, not about the job.** "What are your responsibilities" returns the org chart. "Walk me through yesterday" returns where the time actually went. Prefer questions that make someone remember over questions that make them summarize.

**Park threads out loud.** People hand you something valuable in the middle of an answer to a different question. When you cannot follow it now, say so: "I want to come back to that Auslastung report." Dropping it silently means it never returns, and the person quietly learns their detail did not land.

**Push once, then move on.** Vague answers — "we value quality", "communication could be better" — get one concrete request: a name, a number, a last-time-this-happened. One push usually converts. A second makes people defensive and the session stalls. If it does not land, mark it and continue.

Two questions are worth more than one push because the whole file depends on them: a real sample of their writing, and what systems hold their data. For those, if the first ask fails, switch tactics rather than repeating — the alternatives are in the question banks. Everywhere else, one push is the limit.

**Three markers, and only these three:**

- `[OPEN: what is missing and why]` — not asked, or they could not answer
- `[UNVERIFIED: the claim]` — your inference, not something they said
- `[est]` after any number they estimated rather than knew
- `[web: source]` — found in research, not said by them; drop it once they confirm

Never fill a gap with something plausible. A profile with one invented detail is worse than one with ten visible holes, because the reader cannot tell which parts to trust and stops trusting all of it.

The subtler failure is inference. Someone describes one steady retainer and several one-off jobs, and you write "the retainer is the most profitable work." Nobody said that. Stable and profitable are different, and the truth may be the opposite. Test: can you point at the sentence that gave you this? If not, mark it `[UNVERIFIED: ...]`. Inferences are useful — they just have to be labelled, because an assistant reading later cannot tell the difference.

**Keep hard rules verbatim.** "Nothing sits unanswered past 48 hours", "renewals flagged 15 days out" — carry these word for word. Compressing a list of them into "responsive communication" destroys the entire value: the specific rule is actionable, the summary is not. Same for boundaries — "does not agree deadlines directly with clients" is as operational as any duty and is the first thing lost in tidying. Ask for them directly.

**Use their words.** If they say Mandat, write Mandat. Their abbreviations and jargon belong in the file, with a short gloss where an outsider would stumble. This is what makes the output sound like the inside of that company.

**Follow contradictions with curiosity.** "Earlier you said decisions are made in the team, and now it sounds like everything waits for Martin — how do those fit?" The gap between two answers is usually the most valuable thing in the session.

**Offer uploads instead of questions.** Job description, org chart, OKRs, recent board deck. Reading beats asking.

---

## The block loop

For each block: interview, then write the file, show it, and get a yes before moving on.

Keep the gate light. A file, one line on what is still thin, and "anything wrong?" is enough. Narrating every weakness at every gate is how people stop reading the files by the third one, which destroys the correction the gate exists for.

Each block has a short completion list in the question bank — countable, because "specific enough" is a judgement you will talk yourself out of at minute fifty. Check it before writing. Anything short, ask the one question that fills it; if they cannot answer, mark it `[OPEN: ...]` and move on. A deliberate gap beats a quiet omission.

Where a completion list asks for numbers the person has never tracked, take the estimate and mark it `[est]`. Do not press for precision that does not exist — an unmarked guess in a table is exactly the fabrication this skill exists to prevent.

**Resuming.** If a session is interrupted, read the files already written; the highest-numbered block present is where you stopped. `rules.md` is written last of all, after wiring, so its absence tells you nothing about the blocks. Confirm with the person rather than assuming.

---

## Wiring it in

Not admin — an unwired profile is a document nobody opens. Twenty minutes for a full profile, ten for Short.

The rule that matters: **reference the files, do not upload them.** An uploaded copy goes stale the moment the real file changes, and nothing signals that it has. Store the profile where it is maintained and point the assistant at that location.

Not everything loads on every request; the split and the per-tool detail are in `references/wiring.md`.

**Scale this to the mode.** Short mode produces no `priorities.md`, so the monthly review, the assistant-write-access option, and most of the load split do not apply to it — all its files load every time. Walking someone through maintenance for a file they do not have is how the last ten minutes of a good session turn into a lecture. For Short, do the storage location, the reference-not-upload rule, and stop.

For the fuller modes, set a maintenance date before you finish: monthly, priorities only, written in the file and in their calendar.

**Write `rules.md` after this, not before.** It records decisions that only exist once wiring is done — which files load always, where the set is stored, which tools may load it. Assembled earlier it ships with blanks in exactly the sections that make it work.

---

## Prove it works

Take a real task the person has waiting today and run it twice.

**You cannot run the without-profile half yourself.** The whole interview is in your context; anything you produce as a baseline is theatre. Hand it to them: ask them to open a fresh chat with no profile attached, paste the task, and bring the output back. Then you run the same task with the profile loaded and put the two side by side.

This takes five minutes and it is the difference between a profile someone uses and a profile someone files. If there is no visible gap, the profile is too generic — go back to the weakest block rather than declaring success.

---

## Running this for a group

The interview is one-to-one but parallelizes: everyone runs it at the same time in their own tool while a facilitator circulates and checks quality. That turns a week of scheduling into a half day.

- Six people is the practical ceiling for one facilitator.
- Confirm beforehand that every participant has the skill installed and a tool that supports project knowledge or file references. Discovering either in the room kills the session.
- Open with a before-and-after demo. People interview differently once they have seen what they are aiming at.
- Use Short mode. Six people finishing something beats six people abandoning something better.

**Cheap triangulation.** The largest structural limit below is that one narrator cannot contradict themselves. In a group you can partly get around this: run the company block with two people at different levels, then diff the two accounts. Where they disagree about how work actually happens is the most valuable output of the day. Do not paper over it — write both versions down and mark the disagreement.

---

## What this cannot do

Say this at the start, not in month three. This is one narrator describing themselves or their own company, and more questions do not fix that.

- **No access to their systems.** The largest remaining gap once research is done. How they actually write is in two years of sent mail; what converts and at what price is in the CRM; how the revenue mix shifted is in a spreadsheet. Neither an interview nor the public web reaches any of it. **Ask what systems hold their data and write the answer in as a named gap** — that list is the most useful thing this skill can produce about its own blind spot.
- **No triangulation.** The gap between what leadership believes and what actually happens needs accounts from several levels. See the group note above for a partial workaround.
- **No observation.** Some knowledge only shows up in behaviour — who really decides in a meeting, what everyone quietly works around. People are not aware of it, so it cannot be asked for.
- **No maintenance.** A snapshot drifts. Dating every file limits the damage; it does not prevent it.

For one person, or a small company where the owner holds the whole picture, none of this matters much. For a larger organization this is a strong start and the full picture is a different exercise. `README.md` carries the same list for the person deciding whether to use this at all.
