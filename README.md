# game-studio

Two agent skills that turn a coding agent into a one-person game studio.

| Skill | When it runs | What it does |
|---|---|---|
| [`game-studio-setup`](skills/game-studio-setup/SKILL.md) | Once per project | Bootstraps the AI game-dev environment: installs [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) (82+ skills + router), optionally wires [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) workflow files for Claude Code, and points to [OhMyGame](https://github.com/WhiteTowerAI/ohmygame) when a managed app fits better. |
| [`game-from-idea`](skills/game-from-idea/SKILL.md) | Every game request | Pipeline from raw idea to playable build: one round of clarifying questions → approved one-page brief → stack choice → first playable slice → playtest/polish rounds → handover. |

Both are self-contained `SKILL.md` files in the open Agent Skills format — no
runtime dependencies, no scripts, no network calls required to read them.

## Install

Copy each skill folder into your agent's skills directory:

```text
.claude/skills/     # Claude Code (project)  or ~/.claude/skills/ (global)
.devin/skills/      # Devin (project)        or ~/.config/devin/skills/
.agents/skills/     # Codex, Cursor, Antigravity, Windsurf and most agents
```

Or paste the `SKILL.md` body into your agent's instruction file
(`CLAUDE.md`, `AGENTS.md`, `.windsurfrules`) — it is structured prompt text.

## Typical flow

1. New project → agent runs `game-studio-setup` → skills library installed,
   router wired into `AGENTS.md`/`CLAUDE.md`.
2. "Make me a game about X" → agent runs `game-from-idea` → brief approved →
   build → playtest rounds → playable handover.

## Credits

The workflow distills ideas from three open-source projects:

- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) (Apache-2.0) — engine/discipline/genre knowledge and the playtest-loop methodology.
- [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) (MIT) — brief-first process and studio structure.
- [ohmygame](https://github.com/WhiteTowerAI/ohmygame) (Apache-2.0) — the managed-app alternative.
