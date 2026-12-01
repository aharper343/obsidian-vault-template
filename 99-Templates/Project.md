---
tags: [type/project]
status: active
area: 
due: 
created: {{date:YYYY-MM-DD}}
---
# {{title}}

**Goal:** 
**Done when:** 

## Tasks
- [ ] 

## Notes
- 

## Decisions
```dataview
TABLE status, date AS decided
FROM [[]] AND #type/decision
SORT created DESC
```

## Meetings & notes
```dataview
TABLE tags AS type, created
FROM [[]] AND -#type/decision
SORT created DESC
```
