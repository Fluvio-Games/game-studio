<div align="center">

# game-studio

**Turn your AI coding agent into a one-person game studio.**

Describe a game idea. Your agent asks a few questions, writes a one-page brief,
installs 82 game-dev skills plus a router, builds a playable game, plays it,
tunes it, and hands you something you can actually run.

[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-informational)](https://agentskills.io)
[![Skills](https://img.shields.io/badge/skills-2-brightgreen)](skills/)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Works with **Claude Code, Codex, Devin, Cursor, Antigravity, Windsurf** — any
agent that reads `SKILL.md` files.

</div>

---

## What it does

Two skills, two moments:

### `game-studio-setup` — run once per project

Bootstraps the whole AI game-dev environment:

- Installs [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — 82 skills covering Godot, Unity, Unreal, Phaser, three.js, Roblox, Bevy and more, plus a router that picks the right skill per task.
- Optionally wires [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) workflow files (briefs, stories, reviews) when the agent is Claude Code.
- Points you to [OhMyGame](https://github.com/WhiteTowerAI/ohmygame) when a managed desktop app with AI assets and hosted multiplayer fits better than a repo you maintain.
- Writes a minimal project instruction file (`AGENTS.md` / `CLAUDE.md`) so every future session knows the engine, how to run the game, and the constraints.

### `game-from-idea` — run for every game request

The pipeline from raw idea to playable build:

1. **Capture** — one round of at most 4 questions (each with a "you decide" option), distilled into a one-page brief you approve before anything is built.
2. **Pick the stack** — browser link, Godot, Unity, Unreal, or a greybox prototype, chosen by what the game needs and what the environment can actually run.
3. **Build the first slice** — one complete, fun moment with real controls, retry, juice and audio — not five half-built systems.
4. **Playtest and improve** — the agent plays like a newcomer, then runs improvement passes (Quick Play → Insane budgets) until the game is worth your time.
5. **Hand over** — exact run instructions, controls, what was tested, honest known weaknesses, and next steps only if you ask.

## Try it

```bash
# Install into any project
npx skills add Fluvio-Games/game-studio -y
```

Or copy the folders manually:

```text
.claude/skills/     # Claude Code (project)   or ~/.claude/skills/ (global)
.devin/skills/      # Devin (project)         or ~/.config/devin/skills/
.agents/skills/     # Codex, Cursor, Antigravity, Windsurf, most agents
```

No runtime dependencies, no scripts, no API keys. The skills are structured
prompt files — paste a `SKILL.md` into `AGENTS.md` or `CLAUDE.md` and it works
too. The one-line install command above needs Node.js (`npx`) and network
access; the setup skill also downloads the upstream skills library.

Then just say:

> Make me a 2D roguelike deckbuilder where every card can mutate. You pick the
> engine and art style. I want to play it in the browser.

## Design principles

- **One approval gate.** The brief is the only mandatory checkpoint; after that the agent keeps going until the effort budget or a real blocker.
- **Play before you claim.** "It compiles" is not "it plays." Every handover says exactly what was tested and what still needs a human.
- **Scope discipline.** The brief's "left out" line is binding — new ideas go to a later list, not into the build.
- **Self-contained.** Both skills work alone; they get better when the full skills library is installed, but never require it.

## Credits

Distilled from three open-source projects:

- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — engine/discipline/genre knowledge and playtest methodology (Apache-2.0)
- [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) — brief-first process and studio structure (MIT)
- [ohmygame](https://github.com/WhiteTowerAI/ohmygame) — the managed-app alternative (Apache-2.0)

## License

MIT
