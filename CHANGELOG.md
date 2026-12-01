# Changelog

## Authentication reliability fix – 2026-12-01
- Repair the built-in admin account during startup so `john.doe@company.com` / `admin123` works even when an older localStorage record has a stale password or role.
- Normalize saved email addresses and remove duplicate email records while preserving other team members and their data.
- Harden login input normalization and improve the invalid-credentials message.
- Add asset cache-busting query strings so browsers load the updated authentication code instead of stale cached JavaScript/CSS.
- Preserve existing projects, tasks, notifications, settings and user accounts.

# Changelog

## 2026-12-01
- Fixed demo account seeding so admin and user credentials are available on fresh installs.
- Added a safe LocalStorage migration that adds missing demo accounts without deleting existing registered accounts.
- Hardened sign-in email normalization and registration email validation.
- Added a quick-fill demo user login option.
- Rebuilt the calendar weekday header as a dedicated seven-column row and added complete leading/trailing calendar cells.
- Improved authentication screen styling, focus states, and responsive calendar/dashboard presentation.


## Admin management enhancements
- Added admin project creation, editing, and deletion (including associated task cleanup).
- Added admin team-member creation, role changes, and removal.
- Removing a team member safely unassigns their tasks and removes project memberships.
- Retained existing task assignment controls so admins can assign and reassign tasks to team members.

- Project editing now includes team membership management by member email.
- Documented the browser-only authorization limitation for production deployments.
