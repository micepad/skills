# Micepad Skills

[Agent Skills](https://agentskills.io) for the [Micepad](https://micepad.co) CLI. Platform commands run on the selected server, so available features depend on both the endpoint and the installed launcher.

| Skill | For | Examples |
|---|---|---|
| [`/micepad`](skills/micepad/SKILL.md) | Event managers | Event setup, registration, attendee imports and exports, schedules, speakers, badges, campaigns and check-ins |
| [`/micepad-admin`](skills/micepad-admin/SKILL.md) | Super admins only | Platform metrics, account and user searches, login sessions, gatherings, subscription status and email health |

## [Install and verify](install.md)

Install either skill independently with `npx skills` for Claude Code or another supported agent. Installation doesn’t grant platform access. Confirm the endpoint before logging in or running server commands.

### Manual installation for Claude Code

From a local checkout, link the requested skill into an unused location. Substitute `micepad-admin` for the admin skill.

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/micepad" ~/.claude/skills/
```

Keep the checkout in place. Update it to update linked skills.

## License

MIT
