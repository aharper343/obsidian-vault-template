# Home

New here? Read the [[Vault guide]]. Today's plan lives in the daily note; this page is the week.

## This week
```tasks
not done
path does not include 99-Templates
tags do not include #agenda
(due on or before in 7 days) OR (scheduled on or before in 7 days)
sort by due
sort by priority
limit 15
short mode
```

## Projects
```dataview
TABLE WITHOUT ID file.link AS Project, status, area, due,
  length(filter(file.tasks, (t) => !t.completed)) AS Open,
  choice(status = "active" AND length(filter(file.tasks, (t) => !t.completed)) = 0, "⚠ no next action", "") AS ""
FROM "03-Projects"
WHERE (status = "active" OR status = "on-hold") AND file.name != "README"
SORT due ASC
```

## Inbox
```dataview
LIST FROM "01-Inbox" WHERE file.name != "README"
SORT file.ctime ASC
```

## More
> [!todo]- Promised to others
> ```tasks
> not done
> path does not include 99-Templates
> tags include #promised
> sort by due
> group by function task.description.match(/\[\[([^\]|#]+)/)?.[1] ?? "No person linked"
> short mode
> ```

> [!question]- Waiting for
> ```tasks
> not done
> path does not include 99-Templates
> tags include #waiting
> sort by scheduled
> group by function task.description.match(/\[\[([^\]|#]+)/)?.[1] ?? "No person linked"
> short mode
> ```

> [!note]- Agendas
> ```tasks
> not done
> path does not include 99-Templates
> tags include #agenda
> group by function task.description.match(/\[\[([^\]|#]+)/)?.[1] ?? "No person linked"
> short mode
> ```

> [!example]- Proposed decisions
> ```dataview
> TABLE project, area, created
> FROM #type/decision
> WHERE status = "proposed"
> SORT created ASC
> ```

> [!abstract]- All my open tasks
> ```tasks
> not done
> path does not include 99-Templates
> tags do not include #waiting
> tags do not include #agenda
> sort by due
> group by filename
> short mode
> ```
