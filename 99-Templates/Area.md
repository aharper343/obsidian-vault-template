---
tags: [type/area]
created: {{date:YYYY-MM-DD}}
---
# {{title}}

**Standard to maintain:** 

## Active projects
```dataview
TABLE status, due
FROM "03-Projects"
WHERE contains(string(area), this.file.name) AND status != "done" AND status != "someday"
SORT due ASC
```

## Decisions
```dataview
TABLE status, date AS decided
FROM [[]] AND #type/decision
SORT created DESC
```

## Related notes
```dataview
LIST FROM [[]] AND -"03-Projects" AND -#type/decision
SORT file.mtime DESC
```
