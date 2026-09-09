# context-profile

An Agent Skill that interviews someone and produces a **context profile** — a small set of Markdown files an AI assistant loads so its answers fit the person and the company instead of reading like they came from anywhere.

Most AI output is generic because the model is missing the wrong thing. Not intelligence: the twenty facts that live only in someone's head. How they decide. Who has to approve anything over a certain amount. What they are actually trying to finish this quarter. Which three phrases make them close the tab.

This skill gets those out through an interview and writes them into files the assistant reads every time.

## What it produces

**Short** (~30 min) — `company.md`, `style.md`, `rules.md`. Solves the most common complaint and is the version people finish. Start here.

**Person** (~90 min) — the short set plus `role.md`, `team.md`, `priorities.md`

**Company** (~2 h) — `company.md`, `people.md`, `how-we-work.md`, `priorities.md`, `rules.md`

Timings include wiring and the proof step at the end, not just the questions.

Plain Markdown. Portable between Claude, ChatGPT, and Copilot. Yours to edit, version, and take elsewhere.

## Install

**Claude Code**

```bash
git clone https://github.com/aiffective-yhi/context-profile.git ~/.claude/skills/context-profile
```

Or drop it into a single project instead of globally: clone to `.claude/skills/context-profile` inside the repo you want it in.

**Claude Desktop / claude.ai** — upload the folder as a skill in Settings → Capabilities.

**ChatGPT, Copilot, or anything else** — the skill is plain Markdown. Paste `SKILL.md` into a custom GPT's instructions or a system prompt, and attach the two `references/` files it points at. You lose automatic triggering; everything else works.

Then just ask for it in normal words:

> *"build me a context profile"*
> *"the AI keeps writing stuff that doesn't sound like us"*
> *"interview me about my company"*
> *"Kontextprofil erstellen"*

It works in whatever language you speak to it. The interview adapts; the files come out in your language.

## What a session looks like

1. **Research** (~15 min, before you start) — it reads your website, the company register, your public work, and opens by telling you what it found and asking what's wrong with it. Correcting is faster than composing.
2. **Interview** — one question at a time. It pushes back once when an answer is too vague to be useful, and marks what you couldn't answer rather than filling it in.
3. **Wiring** — where the files live, what loads when, and a maintenance date.
4. **Proof** — you run one real task in a fresh chat without the profile, then again with it. Five minutes, in a second window. This is the step that tells you whether any of it was worth the time.

Start with Short mode. It's the version people finish.

## How it works

The skill runs the interview and you answer. It asks one question at a time, pushes back once when an answer is too vague to be useful, and marks gaps as `[OPEN]` rather than filling them with something plausible — a profile with one invented detail is worse than a profile with ten visible holes, because you stop being able to tell which parts to trust.

It writes one file at a time and shows you each one before moving on.

At the end it wires the files into your tool, then has you run a real task twice — once in a fresh chat with no profile, once with it loaded — so you can see for yourself whether the time was worth anything.

It also asks, before the questions start, where these files will be stored and whether your organization has rules about what may go into your AI tool. The profile ends up holding revenue, dependencies, and internal sensitivities, so that is a decision worth making at the beginning rather than the end.

## What it can't do

This is **one person describing themselves or their own company.** That has a hard limit, and more questions do not fix it:

- **No access to your systems.** The biggest one. Plenty of what makes context sharp is sitting in your sent mail, your CRM, your invoicing tool, your spreadsheets — how you actually write, what actually converts, at what price, and how that has shifted. An interview cannot reach any of it.
- **No triangulation.** The valuable thing in organizational context is the gap between what leadership believes happens and what actually happens. Finding it means comparing accounts from people at different levels. One narrator cannot usefully contradict themselves.
- **No observation.** Some knowledge only shows up in behavior — who really decides in a meeting, what everyone quietly works around. You cannot ask for it, because people are not aware of it.
- **No maintenance.** A profile is a snapshot. Reality drifts, and stale context makes answers worse rather than leaving them neutral.

For an individual, or a small company where the owner genuinely holds the whole picture, this gets you most of the way. For a larger organization it is a strong start and an honest one — the full picture is a different kind of exercise.

## Credit

Built by [AI-ffective](https://ai-ffective.ch). The document structure and the selective loading rule follow [Felix Schlenther / AI FIRST](https://ai-first.ai/insights/wie-du-ein-kontextprofil-fuer-ki-agenten-erstellst); the interviewing method, the quality bar, and the wiring guidance are ours.

## License

MIT. See `LICENSE`.
