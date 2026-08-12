# Jira-Board

**Resume line:** Jira practice board — sample incident queue (priority, status, close notes)

## What this is
v1 lab: a **Jira-only** help-desk style board with sample incidents.
Use this if you want a simple Jira proof before the full osTicket compare (`ITSM-incidentqueue`).

## Status
TEMPLATE — complete board + screenshots, then push as `Jira-Board`.

## Resume one-liner (when done)
Jira practice board: sample incident queue (priority, status, close notes)

## Setup
1. Free Jira: https://www.atlassian.com/software/jira/free
2. Create project: `Help Desk Lab` (Kanban or JSM if available)
3. Columns (example): `To Do` · `In Progress` · `Waiting` · `Done`
4. Create issues INC-1…INC-5 (see `tickets/`)
5. For each: set **priority**, move **status**, add **close notes**
6. Screenshots → `screenshots/`

## Sample issues
| Key | Summary | Priority |
|-----|---------|----------|
| HD-1 | Cannot sign in | Highest |
| HD-2 | VPN failed | High |
| HD-3 | Email down | Medium |
| HD-4 | Slow laptop | Medium |
| HD-5 | Folder access request | Low |

## Screenshot names
```
screenshots/jira-board-overview.png
screenshots/jira-issue-open.png
screenshots/jira-priority.png
screenshots/jira-status-progress.png
screenshots/jira-close-notes.png
screenshots/jira-done-column.png
```

## Close-note template
```
Root cause:
What I did:
User confirmed:
```

## Push
```bash
cd Jira-Board
git init
git add .
git commit -m "v1: Jira practice board scaffold"
git branch -M main
git remote add origin https://github.com/arthurperch/Jira-Board.git
git push -u origin main
```

## Done when
- [ ] Board with 5 issues
- [ ] Priority + status + close notes visible
- [ ] Screenshots committed
- [ ] Public repo

## Note
When `ITSM-incidentqueue` is done, you can keep this repo as Jira-only proof or point resume at ITSM only (avoid listing both if redundant).
