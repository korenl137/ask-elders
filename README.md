# ask-elders

An agent skill for the question "how did experts, seniors or others do this?"

It surveys how practitioners and earlier builders handled what you are about to
do, including adjacent fields that solved the same kind of problem, and gives
approach candidates plus a recommendation fitted to your situation.

What it does differently from a plain search:

- Works with rich session context (one recommendation) and with almost none
  (states its assumptions, gives branches by condition).
- Labels each point as Verified (the page was read), Reported (summary or
  snippet) or Judgment (the agent's own).
- Says what it could not read and what it did not find. It does not invent
  sources, people or quotes.
- Skips the process for questions one search can settle.

The survey is read-only. After you choose an approach, the skill can draft a decision entry with your rationale and the sources that informed it. Ask it to save the entry to your existing decision log.

Status: draft 0.1.0. A first comparison (2026-11-07) ran the four cases in
`skills/ask-elders/evals/scenarios.json` once each against a plain prompt that
also searched the web, with sub-agents following `SKILL.md` and a blind grader.
The skill answers were preferred in the three research cases, with no invented
sources in either arm. One run per case and no native skill loading, so treat
it as a first check, not proof.
When running the scenarios, set `ASK_ELDERS_CONFIG` to the absolute path of
`skills/ask-elders/config.example.toml`, or of the file a case names, so a
settings file on the machine does not change the result.
 A trigger check in a scratch project (5 asking
and 5 non-asking questions, 3 runs each, first response only) fired the skill on
13 of 15 asking runs and on none of the 15 non-asking runs, where neighboring
skills took over.

## Install

The skill is the folder `skills/ask-elders/`. It works with any agent that
reads `SKILL.md` skills (Claude Code, Codex, and others).

```bash
git clone https://github.com/korenl137/ask-elders.git ~/src/ask-elders
ln -s ~/src/ask-elders/skills/ask-elders ~/.claude/skills/ask-elders    # Claude Code
ln -s ~/src/ask-elders/skills/ask-elders ~/.agents/skills/ask-elders    # Codex
```

## Use

Ask in plain words: "how did experts do this?", "has anyone built this?",
"what's the standard way to show this?"

## Settings

Four amounts have defaults you can change: candidate rows (5), rows for
lesser-known cases (1), collectors for a broad question (3) and clarifying
questions (1). Copy [`config.example.toml`](skills/ask-elders/config.example.toml)
to `$ASK_ELDERS_CONFIG`, `$XDG_CONFIG_HOME/ask-elders/config.toml` or
`~/.config/ask-elders/config.toml` and edit it. The skill reads the first of
these whose variable is set (else the last) and does not fall back further.
What you ask in the conversation wins over the file.
