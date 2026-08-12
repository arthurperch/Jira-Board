# Jira-Board

**Public lab:** Jira practice board — sample help-desk incident queue  
**Owner:** Oleg Perchatkin (`arthurperch`)  
**Status:** v1 scaffold — complete board + screenshots before resume link  

---

## Resume one-liner (when complete)

```
Jira practice board: sample incident queue (priority, status, close notes)
```

---

## Why this lab exists

Many JDs say **Jira** specifically. This is a focused Jira-only board so you can demo:

- backlog / board columns  
- priority  
- status transitions  
- close notes a next tech can trust  

If you also finish `ITSM-incidentqueue`, you may list **only ITSM** on the resume and keep this repo as extra proof.

---

## What you will prove

| Skill | Evidence |
|--------|----------|
| Jira project/board setup | Board overview screenshot |
| Priority | Highest → Low on sample issues |
| Status workflow | To Do → In Progress → Done |
| Documentation | Close notes on resolved issues |
| Help-desk framing | Ticket titles match real desk work |

---

## Prerequisites

1. Jira Cloud free: https://www.atlassian.com/software/jira/free  
2. Optional: Jira Service Management free if available  
3. ~30–60 minutes + screenshots  

---

## Exact setup steps

### 1. Create the site/project
1. Go to Atlassian → create/open Jira  
2. Create project named **Help Desk Lab**  
3. Type: Kanban (or JSM request queue if using Service Management)  

### 2. Configure board columns
Suggested columns:

| Column | Meaning |
|--------|---------|
| To Do | New / triage |
| In Progress | Actively working |
| Waiting | User or vendor |
| Done | Resolved / closed |

### 3. Create sample issues

Use keys as Jira assigns them; track locally as HD-1…HD-5:

| Local ID | Summary | Priority | Type idea |
|----------|---------|----------|-----------|
| HD-1 | Cannot sign in | Highest | Incident |
| HD-2 | VPN connection failed | High | Incident |
| HD-3 | Email not sending | Medium | Incident |
| HD-4 | Laptop running slow | Medium | Incident |
| HD-5 | Request access to shared folder | Low | Service request |

### 4. Work each issue end-to-end
For each HD:

1. Open issue → set **Priority**  
2. Move to **In Progress**  
3. Add **Work note** (checks performed)  
4. Add **Close notes** using template below  
5. Move to **Done**  
6. Fill matching file under `tickets/`  

### 5. Screenshots (required)

Save under `screenshots/`:

```
jira-board-overview.png
jira-issue-open.png
jira-priority.png
jira-status-progress.png
jira-close-notes.png
jira-done-column.png
```

Blur emails and real account names.

---

## Close-notes template

```
Root cause:
What I did:
User confirmed:
Follow-up:
```

---

## Work-note examples (copy/adapt)

**HD-1 sign-in**
```
Checked account enabled status, recent sign-in errors, and password reset path.
Verified user could sign in after reset. No MFA device lock found in lab.
```

**HD-2 VPN**
```
Confirmed client config, DNS reachability, and gateway path in lab notes.
User reconnected after profile repair. Documented steps for next tech.
```

---

## Folder layout

```
Jira-Board/
  README.md
  tickets/HD-1.md … HD-5.md
  screenshots/
```

---

## Definition of done

- [ ] Project + board exist  
- [ ] 5 issues with priority  
- [ ] Status moves visible  
- [ ] Close notes on completed issues  
- [ ] All screenshots committed  
- [ ] README status → **COMPLETE**  
- [ ] Public repo linked from resume only after complete  

---

## Related repo

- Full osTicket + Jira compare: [`ITSM-incidentqueue`](https://github.com/arthurperch/ITSM-incidentqueue)

---

## Links

- Jira free: https://www.atlassian.com/software/jira/free  
- Atlassian Jira guides: https://www.atlassian.com/software/jira/guides  

---

## License

Portfolio lab docs. Lab data only. No warranty.
