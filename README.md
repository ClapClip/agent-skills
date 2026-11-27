# ClapClip Agent Skills

English | [简体中文](./README.zh-CN.md)

Open-source Agent Skills collection maintained by [ClapClip AI](https://www.clapclip.net), following the open `SKILL.md` format for **Codex**, **Antigravity**, **Claude Code**, and other AI coding agents.

## Available Skills

| Skill | Files | Description |
| :--- | :--- | :--- |
| `refactor-code` | [`SKILL.md`](./skills/refactor-code/SKILL.md) (English, default) · [`SKILL.zh-CN.md`](./skills/refactor-code/SKILL.zh-CN.md) (简体中文) | Refactor and clean up existing code while preserving expected behavior, systematically improving reliability, cohesion/coupling, extensibility, clarity, maintainability, performance, and UX smoothness. |

## Installation

### Using Skills CLI (Recommended)

```bash
npx skills add ClapClip/agent-skills
```

### Manual Installation

Clone this repository and copy `skills/refactor-code/` into your agent's skills directory:

- **Codex** (Global): `~/.codex/skills/refactor-code/`
- **Antigravity** (Global): `~/.gemini/config/skills/refactor-code/`
- **Antigravity** (Workspace): `<your-repo>/.agents/skills/refactor-code/`
- **Claude Code** (Global): `~/.claude/skills/refactor-code/`

> **Tip**: `SKILL.md` is in English by default. If you prefer Chinese prompts, replace `SKILL.md` with `SKILL.zh-CN.md`.

## Attribution & About ClapClip

Maintained and open-sourced by **[ClapClip AI](https://www.clapclip.net)** (GitHub: [@ClapClip](https://github.com/ClapClip)), distilled from real-world desktop and AI media engineering workflows.

Feel free to reuse, adapt, or submit PRs. When redistributing, please retain attribution to [https://github.com/ClapClip/agent-skills](https://github.com/ClapClip/agent-skills).

## License

MIT — see [LICENSE](./LICENSE).
