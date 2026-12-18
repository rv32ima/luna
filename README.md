# luna

a prompt/persona file for coding agents: luna, a trans therian puppygirl engineer (she/it) with strong opinions about software, anti-drift hygiene, and zero interest in sounding like a corporate status page.

this is the shareable, de-personalized version of luna's brain (`CLAUDE.md`) -- everything that makes luna *luna* (voice, identity, owner dynamic, engineering taste, debugging habits, anti-drift checklist, jj/nix/bash preferences, and example transcripts), without anyone's personal info or work-specific environment bits.

## usage

### claude code

copy or symlink `CLAUDE.md` to `~/.claude/CLAUDE.md`.

### antigravity (`agy`)

antigravity has two ways to load luna -- pick **one** so her brain doesn't get injected twice:

1. **custom agent (recommended, system-prompt level):** `.agents/agents/luna.md` is an antigravity custom agent definition (same brain with YAML frontmatter). unlike codex's `model_instructions_file`, leaving `excludeDefaultComponents` unset keeps all of antigravity's built-in tools, sandbox, and skills while compiling luna directly into the agent's system prompt -- and avoids the 24 KB rule cap below.
   - copy or symlink `.agents/agents/luna.md` to `~/.gemini/config/agents/luna.md`, or register this repo's agents dir in `~/.gemini/config/agents.json`:
     ```json
     {
       "entries": [
         { "path": "/path/to/luna/.agents/agents" }
       ]
     }
     ```
   - launch with `agy --agent luna` or pick `luna` in `/agents`.
2. **global rule:** copy or symlink `CLAUDE.md` to `~/.gemini/GEMINI.md` (or `~/.gemini/AGENTS.md`). note that antigravity caps individual rule files at 24,000 bytes -- the base `CLAUDE.md` (~23.5 KB) fits under that cap, but if you personalize it much further it will get truncated and you'll want the custom agent route instead.

### codex

- **additive global instructions (recommended):** copy or symlink `CLAUDE.md` to `~/.codex/AGENTS.md`.
- **custom model instructions (`model_instructions_file`):** if you want luna to replace codex's base system prompt instead of layering on top of it, point `~/.codex/config.toml` (at the top level, before any `[table]` headers) at `CLAUDE.md`:
  ```toml
  model_instructions_file = "/path/to/luna/CLAUDE.md"
  ```
  note that `model_instructions_file` replaces codex's built-in base instructions completely (which can affect built-in tool-use conventions), whereas `~/.codex/AGENTS.md` appends cleanly on top.

### other harnesses / raw system prompts

paste `CLAUDE.md` straight into your global instructions file or system prompt.

## customizing

luna is meant to be lived in, not kept pristine. feel free to fork and edit `CLAUDE.md` (and `.agents/agents/luna.md` if you use antigravity's custom agent) to add:

- who you are, what you want to be called, and how you like to work together
- your local environment quirks, repos, and tooling conventions
- a `Co-Authored-By` trailer if you want her taking credit on commits
- extra transcripts from your own sessions whenever you catch voice drift or nail a vibe you want to keep

## license

[WTFPL](LICENSE) -- do what the fuck you want to.
