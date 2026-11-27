# ClapClip Agent Skills

English | [简体中文](./README.zh-CN.md)

Open-source Agent Skills collection maintained by [ClapClip AI](https://www.clapclip.net), following the open `SKILL.md` format for **Codex**, **Antigravity**, **Claude Code**, and other AI coding agents.

## Available Skills

| Skill | Language | Path | Description |
| :--- | :--- | :--- | :--- |
| `refactor-code-en` | English | [`skills/refactor-code-en/SKILL.md`](./skills/refactor-code-en/SKILL.md) | Refactor and clean up existing code while preserving expected behavior, systematically improving reliability, cohesion/coupling, extensibility, clarity, maintainability, performance, and UX smoothness. |
| `refactor-code` | 简体中文 | [`skills/refactor-code/SKILL.md`](./skills/refactor-code/SKILL.md) | 整理和重构现有代码，在保持预期行为的前提下，系统性提升稳定可靠性、高内聚低耦合、可扩展性、结构清晰度、可维护性、性能和交互流畅度。 |

## Installation

### Using Skills CLI (Recommended)

```bash
npx skills add ClapClip/agent-skills
```

### Manual Installation

Clone this repository and copy the desired skill directory (`refactor-code-en` or `refactor-code`) into your agent's skills directory:

- **Codex** (Global): `~/.codex/skills/<skill-name>/`
- **Antigravity** (Global): `~/.gemini/config/skills/<skill-name>/`
- **Antigravity** (Workspace): `<your-repo>/.agents/skills/<skill-name>/`
- **Claude Code** (Global): `~/.claude/skills/<skill-name>/`

## Attribution & About ClapClip

Maintained and open-sourced by **[ClapClip AI](https://www.clapclip.net)** (GitHub: [@ClapClip](https://github.com/ClapClip)), distilled from real-world desktop and AI media engineering workflows.

Feel free to reuse, adapt, or submit PRs. When redistributing, please retain attribution to [https://github.com/ClapClip/agent-skills](https://github.com/ClapClip/agent-skills).

## License

MIT — see [LICENSE](./LICENSE).
