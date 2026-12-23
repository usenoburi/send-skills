# Noburi Send skills for AI agents

Agent skills that teach coding assistants (Claude Code, and any tool that reads `SKILL.md` folders) how to integrate [Noburi Send](https://send.noburi.space) correctly.

| Skill             | Covers                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| `noburi-send`     | Sending with the API, test and live keys, idempotency, error codes, limits, webhook signatures   |
| `noburi-send-cli` | The `pulsesend` command: sending from a terminal or CI, `--json` scripting, debugging deliveries |

## Install

Claude Code, for every project:

```bash
git clone https://github.com/usenoburi/send-skills.git ~/.local/share/send-skills
ln -s ~/.local/share/send-skills/noburi-send ~/.claude/skills/noburi-send
ln -s ~/.local/share/send-skills/noburi-send-cli ~/.claude/skills/noburi-send-cli
```

For one project only, copy the folders into `.claude/skills/` at its root. `git pull` in the clone updates the linked skills.

Other agents: point them at the `SKILL.md` files; each one is self-contained, with details in `references/`.

## Contents

```
noburi-send/
  SKILL.md
  references/examples.md   # Node, Laravel, Python, PHP, Go
  references/errors.md     # every error code and the retry policy
  references/limits.md
  references/webhooks.md   # signature verification in four languages
noburi-send-cli/
  SKILL.md
```

Documentation: https://docs.send.noburi.space

This repository mirrors the `skills/` folder of the Noburi Send monorepo.

## License

MIT
