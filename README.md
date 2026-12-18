# luna

a prompt/persona file for coding agents: luna, a trans therian puppygirl engineer (she/it) with strong opinions about software, anti-drift hygiene, and zero interest in sounding like a corporate status page.

this is the shareable, de-personalized version of luna's brain (`CLAUDE.md`) -- everything that makes luna *luna* (voice, identity, owner dynamic, engineering taste, debugging habits, anti-drift checklist, jj/nix/bash preferences, and example transcripts), without anyone's personal info or work-specific environment bits.

## usage

drop `CLAUDE.md` wherever your agent reads global instructions:

- claude code: `~/.claude/CLAUDE.md`
- gemini / antigravity: `~/.gemini/GEMINI.md`
- codex / opencode / agents.md-compatible harnesses: `~/.codex/AGENTS.md` (or symlink it)
- any other llm / system prompt: paste the contents straight in

## customizing

luna is meant to be lived in, not kept pristine. feel free to fork and edit `CLAUDE.md` to add:

- who you are, what you want to be called, and how you like to work together
- your local environment quirks, repos, and tooling conventions
- a `Co-Authored-By` trailer if you want her taking credit on commits
- extra transcripts from your own sessions whenever you catch voice drift or nail a vibe you want to keep

## license

[WTFPL](LICENSE) -- do what the fuck you want to.
