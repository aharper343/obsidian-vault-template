---
tags: [type/review]
created: {{date:YYYY-MM-DD}}
---
# Weekly review {{date:YYYY-MM-DD}}

## 1. Get clear
- [ ] Process [[Home#Inbox|Inbox]] to zero: file, link, or delete
- [ ] Sweep "Captured" in this week's daily notes
- [ ] Empty other capture spots (email, phone notes, paper)

```dataview
LIST FROM "02-Daily" AND #type/daily
WHERE file.day >= date("{{date:YYYY-MM-DD}}") - dur(7 days) AND file.name != "README"
SORT file.day ASC
```

## 2. Get current
- [ ] Chase or re-date everything in Waiting for
- [ ] Check Promised: still on track? Renegotiate early if not
- [ ] Give every stalled project a next action, or change its status
- [ ] Look at the next two weeks of due dates and the calendar
- [ ] Move proposed decisions forward: decide, or note what's blocking

### Waiting for
```tasks
not done
path does not include 99-Templates
tags include #waiting
sort by scheduled
```

### Promised
```tasks
not done
path does not include 99-Templates
tags include #promised
sort by due
```

### Stalled projects
```dataview
LIST FROM "03-Projects"
WHERE status = "active" AND file.name != "README"
  AND length(filter(file.tasks, (t) => !t.completed)) = 0
```

### Proposed decisions
```dataview
TABLE project, area, created
FROM #type/decision
WHERE status = "proposed"
SORT created ASC
```

### Done but not archived
```dataview
LIST FROM "03-Projects"
WHERE status = "done" AND file.name != "README"
```

## 3. Get creative
- [ ] Scan Someday/on-hold: promote, keep, or drop

```dataview
TABLE status, area
FROM "03-Projects"
WHERE (status = "someday" OR status = "on-hold") AND file.name != "README"
```

## Notes
- 
