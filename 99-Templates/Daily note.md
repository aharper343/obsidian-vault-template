---
tags: [type/daily]
created: {{date:YYYY-MM-DD}}
---
# {{date:ddd, MMM D, YYYY}}

## Top 3
- [ ] 
- [ ] 
- [ ] 

## Log
- 

## Captured
<!-- quick thoughts and ideas; file anything worth keeping -->
- 

## Today
```tasks
not done
path does not include 99-Templates
tags do not include #waiting
tags do not include #agenda
(due on or before {{date:YYYY-MM-DD}}) OR (scheduled on or before {{date:YYYY-MM-DD}})
sort by priority
sort by due
short mode
```

## Follow up
```tasks
not done
path does not include 99-Templates
tags include #waiting
(scheduled on or before {{date:YYYY-MM-DD}}) OR (due on or before {{date:YYYY-MM-DD}})
sort by scheduled
short mode
```

## Meetings
```dataview
LIST FROM #type/meeting
WHERE date = this.file.day
SORT file.name ASC
```

## Notes created today
```dataview
TABLE WITHOUT ID file.link AS Note, tags AS Type, file.folder AS Folder
WHERE (created = this.file.day OR (!created AND file.cday = this.file.day))
  AND file.path != this.file.path
  AND !contains(file.folder, "99-Templates")
SORT file.ctime ASC
```
