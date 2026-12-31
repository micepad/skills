---
name: micepad-admin
description: >
  Micepad platform administration for super admins. Monitor platform health,
  manage accounts, users, gatherings, subscriptions, and email deliverability.
  Private skill — requires super admin access to the Micepad platform.
license: proprietary
compatibility: Requires the Micepad CLI binary (`micepad`) installed and authenticated as a super admin.
metadata:
  author: Micepad Team
  version: 0.1.0
invocable: true
argument-hint: "[action] [args...]"
triggers:
  - micepad admin
  - micepad dashboard
  - micepad accounts
  - micepad users
  - micepad subscriptions
  - micepad gatherings
  - micepad emailcheck
  - platform stats
  - admin dashboard
  - email health
  - email deliverability
  - new signups
  - login sessions
  - audit log
  - ip address
---

# Micepad Admin Skill

Private, for **Micepad super admins** only. Regular event managers should use `/micepad`.

## Before acting

**Verify the intended endpoint privately before connecting.** Never assume alpha or production. Use the same target for discovery, login, operations and retries. Stop if unsure.

- **URL override (examples):** verify the exported `MICEPAD_URL` in the calling shell. Use **no** `-e` or `--env`. `micepad version` reports the effective `Server` without selectors and may check for updates online. Keep output private. `micepad --version` only identifies the binary.
- **Named environment instead:** privately verify the exact name and URL in `micepad env`, then pass `-e` with that exact name throughout. Names can be remapped. A selector overrides `MICEPAD_URL`; even a typo can route to production. The URL override outranks saved selection.

**Never fabricate commands.** Check that server’s tree and each leaf’s `--help`. Some trees use underscores for hyphens. If nested help shows only a group, use `help` immediately before the leaf and keep the full path from the tree. Stop if the command, arguments or flags are missing, even on exit 0.

```bash
MICEPAD_URL="${MICEPAD_URL:?}" micepad tree
MICEPAD_URL="${MICEPAD_URL:?}" micepad --help whoami
MICEPAD_URL="${MICEPAD_URL:?}" micepad admin users list --help
MICEPAD_URL="${MICEPAD_URL:?}" micepad admin users help list
```

**Verify identity** with `whoami` on that endpoint (private `login` if needed). It shows the user and selected account/event names, **not roles**. Verify super admin access independently; a visible tree or successful dashboard isn’t proof. Stop if unverified or denied.

List/show before modifications. Verify the exact target and authorized scope, inspect the result and read back on the same endpoint. Never expose credentials, tokens, session details or sensitive user data. Keep environment listings, sensitive endpoint URLs, authorization URLs and session URLs private.

## Platform reads

Commands below omit the same launcher prefix. Admin queries are platform-wide, not limited by the selected event.

| Command | Use |
|---|---|
| `admin dashboard` | Users, new today, DAU/MAU, accounts and events. `published_events` counts literal `published`, not `upcoming` or `live` |
| `admin accounts list --search "Acme"` | Account name; returns account IDs |
| `admin users list --search "Sam"` | First name, last name or email; ordered by last login, not signup |
| `admin gatherings list --search "Summit"` | Event name; optional `--status`. Returns slugs, event-local start dates and zones |
| `admin subscriptions list` | Check returned status; not restricted to active subscriptions |

Page these four lists with `--page` and `--limit` (defaults 1/20). For signup monitoring, check the dashboard, then filter users with Ransack, e.g. `--filter "email_cont=example.com,created_at_gteq=2026-01-01"`. Predicates are model-specific; verify results rather than assuming filters applied.

Use `--json` where advertised. Expect an object for the dashboard and arrays for tables, not scoped event envelopes. Even JSON may contain truncated values. Check output and stderr for errors or plain text, not just exit status.

## Login sessions and forced logout

1. Resolve one user from `admin users list`; don’t infer identity from a partial name or truncated email. Use the returned ID in `admin users sessions USER_ID` (paged, 20 by default). `--current` filters to activity in the last 24 hours, not all valid sessions.
2. **Forced logout is immediate, without a confirmation prompt.** Only for the authorized target, use `admin users delete_session USER_ID SESSION_ID` with IDs from the lookup and that user’s list. For an explicitly requested logout of **all** their sessions, replace `SESSION_ID` with `--all`. Never combine them: `--all` wins, across all pages, including older sessions.
3. Re-list sessions without `--current` and check all relevant pages. A not-found message is not confirmation.

## Email health

| Read-only command | Scope |
|---|---|
| `admin emailcheck app` | Platform SES connectivity, sending quota, default domain, DKIM and configuration set |
| `admin emailcheck accounts` | Stored configurations across accounts; verification, DNS indicators and sending status. Paged, 50 by default |
| `admin emailcheck list EMAIL` | Delivery logs; address matching can include partial matches |
| `admin emailcheck status TRACKING_ID` | Verify the matching delivery log; `--watch` polls for up to 60 seconds |

**Test sends are not diagnostics-only.** Use only for authorized sends to the verified admin login address:

- `admin emailcheck account ACCOUNT_ID` (singular) checks that account’s config and attempts a real test send even if checks fail. For an audit, use plural `accounts` instead.
- `admin emailcheck send` may also prompt to remove the address from SES suppression. Removal is a separate change, not implied by a test request.
- `admin emailcheck campaign CAMPAIGN_ID` renders real participant data into the test sent to the admin.

Verify recipient and timing against the log before attributing a tracking ID to a send. A send attempt isn’t proof of delivery.
