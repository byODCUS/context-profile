# Wiring and maintenance

A profile that nobody wired in is a document nobody opens. This is the last twenty minutes of the session and it is not administrative overhead — it is what determines whether any of the previous hour matters.

---

## The rule underneath all of it

**Reference the files. Do not upload them.**

A file pasted into a chat is a copy, and it starts going stale the moment it lands. Two weeks later the person edits the real file, the assistant keeps answering from the copy, and nobody notices because the answers still sound confident.

Store the profile where it actually gets maintained — a synced folder, a repository, a shared workspace — and point the assistant at that location. Then the person edits one file and every assistant reading it is current.

**Test it in one minute:** change a line in a profile file, ask the same question again, see whether the answer moves. If it does not, either the wiring is broken or the tool only accepts copies — check which before blaming the profile.

---

## Per tool

**Claude Projects** — put the files in project knowledge. If they live in a synced folder, connect that folder rather than uploading copies. Set the project instructions to name the files and say to read them before answering.

**Claude Code** — keep them in the repo, typically under `.claude/`, and reference them from `CLAUDE.md`. This is the cleanest setup: the files are versioned, diffable, and the assistant reads them from disk every time.

**ChatGPT** — Projects with files attached, or a custom GPT with knowledge files. Neither reads from a folder, so both are copies and both fail the sync test above by design. If this is the tool, the wiring rule cannot be satisfied and the fallback is explicit: a calendar reminder to re-upload after every edit, and a line in `rules.md` saying the attached copy may be out of date. Say this out loud rather than leaving the person believing they have a live setup.

**Copilot** — point at the files in SharePoint or OneDrive. Reference by location.

**Anything else** — the question to ask is always the same: can this tool read a file from a location I control, or does it only accept copies? If only copies, the maintenance reminder is mandatory.

The system prompt has to name the location and instruct the assistant to read before answering. Wording like "consult if relevant" reliably resolves to never.

---

## What loads when

Every file in the context window costs attention. Loading everything on every request makes answers worse, not better — the relevant detail gets diluted by the irrelevant.

**This table is the single source of truth for the load split.** It is written into `rules.md` at the end of the session, and `rules.md` itself always loads — an assistant that cannot read its own instructions is the one failure mode worth engineering out.

| Profile | Always | On demand |
|---|---|---|
| Person | `rules.md`, `company.md`, `style.md` | `role.md`, `team.md`, `priorities.md` |
| Company | `rules.md`, `company.md` | `people.md`, `how-we-work.md`, `priorities.md` |

Identity and tone cover the large majority of daily work: writing, drafting, summarizing, thinking something through. The rest comes in when the task calls for it — planning, prioritizing, working out who needs to be involved.

---

## Keeping it alive

**Monthly, priorities only.** Ten minutes. Put a specific date in the file and in the calendar. Even when nothing has changed, confirm the date — a file that says "as of" three months ago gets ignored, and rightly so.

**On events, immediately.** Someone joins or leaves, a role changes, the strategy shifts, a major project starts or ends. These are the changes that make a profile actively wrong rather than merely dated.

**Yearly, the whole thing.** Read it end to end and ask whether it still describes reality. Most of it will hold. The parts that do not are usually the parts written most confidently at the time.

### Letting the assistant maintain it

Once someone trusts the setup, the assistant can update the profile itself — when a conversation reveals that a stored fact is out of date, it proposes the change and writes it after confirmation. This handles the file that rots fastest, which is exactly the one people least like maintaining by hand.

Three conditions, all of them:

- **Version history is on.** Cloud file history or git. A bad self-edit has to be recoverable, or this becomes a way to quietly corrupt the profile.
- **Write access to `priorities.md` only.** That is the file that rots fastest and the only one worth automating. Never `rules.md` — an assistant that can edit its own constraints is a different and worse proposition.
- **Changes are visible.** The person should be able to see what changed and when.

This does not replace the monthly review. The assistant only notices what comes up in conversation; whatever never gets mentioned goes stale regardless.

---

## Why profiles die

Name these at the end of a session — each one is preventable and all of them are common: uploaded instead of referenced, priorities never updated, written to sound good rather than true, never proved with a real task, everything loaded on every request.

---

## Storage and confidentiality

The decision itself is made early in the session — see the storage section in `SKILL.md`. What follows is the detail for when the answer is not obvious.

- **Who can read the folder?** A profile in a shared drive is readable by everyone with that drive.
- **What does the AI tool do with it?** Whether uploads are used for training, and where they are processed, varies by tool and by plan. This is the person's decision, not yours — surface it and let them make it.
- **Company rules.** Many organizations restrict what may go into a cloud AI tool, particularly in regulated sectors and under Swiss and EU data rules. If the person does not know their own policy, keep the sensitive material out until they check.

**The split that solves most of this:** a core profile safe to load anywhere, and a short annex — named individuals' weaknesses, exact figures, sensitive internal topics — kept locally and loaded only where allowed. Note in `rules.md` which is which, so a later reader knows the core file is deliberately incomplete rather than thin.
