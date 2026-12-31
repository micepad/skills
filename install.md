# Install Micepad Skills

## 1. Check the launcher

Run `micepad --version` locally. If missing, follow the [Micepad CLI release instructions](https://github.com/micepad/micepad-cli#installation). For attendee imports, verify the build supports stdin uploads; server help alone can’t establish client support.

The installer and `micepad update` may invoke `npx` to install globally or update skills. That step can be skipped or fail independently. The installer can also remove Claude Code’s `find-skills` after a successful add. For a binary-only install, verify the platform archive against the release’s `checksums.txt` and put `micepad` on `PATH`.

## 2. Install only the requested skill

With Node.js and `npx`, check both scopes for Claude Code:

```bash
npx skills list -g -a claude-code
npx skills list -a claude-code
```

If missing, install for this project:

```bash
npx skills add micepad/skills -a claude-code -s micepad
npx skills list -a claude-code
```

For super admins use `-s micepad-admin` instead. For both, specify `-s micepad micepad-admin`. Substitute your agent’s name as needed. For a user-wide install add `-g` to **both** add and list. From this checkout use `.` instead of `micepad/skills`.

Verify the requested name in the listing and reload your agent. For skills managed by the skills CLI, use `npx skills update` in the intended scope. A skill update does not update the launcher.

## 3. Verify the server before login

Skill installation and discovery need no Micepad login. Before using the skill, privately verify the intended endpoint. Never assume alpha or production.

- With an exported `MICEPAD_URL`, verify its value privately and use no selector. `micepad version` shows the effective `Server` without a selector and can check for updates; don’t share its output.
- Alternatively verify the exact name and URL privately with `micepad env`, then pass `-e` with that exact name on every server call. A selector overrides `MICEPAD_URL`; a typo can send requests to production. Without a selector the override wins over saved selection.

Change saved settings only on request. Keep commands and output private; check `micepad env` before and after. Use `micepad configure --url URL` only for the existing active environment or `micepad env add NAME URL` for a verified unused name. `MICEPAD_URL` doesn’t select a saved entry, and older launchers can ignore `-e` here.

On the verified endpoint, inspect the tree and each intended leaf’s help. Example using the URL override:

```bash
MICEPAD_URL="${MICEPAD_URL:?}" micepad tree
MICEPAD_URL="${MICEPAD_URL:?}" micepad --help login
MICEPAD_URL="${MICEPAD_URL:?}" micepad --help whoami
```

If needed, have the user run `login` privately on that same endpoint, visit the printed authorization URL and enter the code in the terminal. Never request or relay the URL, code or session data. For general operations check identity with `whoami`; it doesn’t prove admin access. For imports use the skill’s scoped discovery instead. Stop if the endpoint, identity or required commands are unclear.
