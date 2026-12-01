# CLAUDE.md

This is a personal Obsidian vault for capturing ideas, notes, and to-dos. It is **not a code project** — no builds, tests, or git. Treat everything here as human-readable Markdown that Obsidian renders.

The vault is also a **portable template**: the same skeleton is copied to a work machine. Keep folders, templates, and conventions context-neutral — nothing machine- or employer-specific in the structure itself (content is fine).

## Organization: PARA

Notes are filed by **actionability**, not subject. Folders say *what kind* of note it is; links and tags say *what it relates to*.

| Folder | Holds | Test |
|---|---|---|
| `01-Inbox/` | Unsorted capture; new notes default here. Emptied weekly. | "Haven't decided yet" |
| `02-Daily/` | Anything dated, in monthly subfolders: daily notes `YYYY-MM/YYYY-MM-DD`; meetings and weekly reviews `YYYY-MM/YYYY-MM-DD Title` | "Is this about a specific day?" |
| `03-Projects/` | Efforts with a goal and an end | "Will this be *done*?" |
| `04-Areas/` | Ongoing responsibilities, one hub note each (Home, Finance, Team…), plus Decision notes | "Is this a standard I maintain?" |
| `05-Topics/` | PARA "Resources": one **hub note** per subject, plus research and reference notes (flat, not in subject subfolders) | "Might this be useful someday?" |
| `06-People/` | One note per person, full name as title | — |
| `90-Archive/` | Finished projects, retired areas/topics | "Am I done with this?" |
| `99-Templates/` | Note templates | — |
| `Home.md` | Weekly dashboard: this week's tasks, projects, inbox; folded: promised, waiting, agendas, proposed decisions | — |
| `Vault guide.md` | Human-readable explanation of this system (CLAUDE.md is the version for Claude) | — |

Each folder has a `README.md` explaining its purpose (also keeps empty folders when copying the template). Don't delete them; exclude them from queries with `file.name != "README"`.

### Filing rules
- Unsure where something goes → `01-Inbox/`. Don't invent new top-level folders; ask first.
- Ideas are a *stage*, not a folder: capture in Inbox tagged `#type/idea`, later promote to a Project or link into a Topic.
- Research/technology notes are **not** filed by subject. They live flat in `05-Topics/`, tagged with a type (`#type/research`) and linked to the topic (`[[Kubernetes]]`); the hub note collects them via backlinks.
- Decisions (`type/decision`) live in `04-Areas/` — an accepted decision is a standard you maintain. Link the `project` and `area`. When the area has several, use a subfolder named after the area. Never delete a superseded decision; set `status: superseded` and link its replacement.
- Meetings and weekly reviews go in the matching `02-Daily/YYYY-MM/` folder, named `YYYY-MM-DD Title`.
- Projects link to their Area via the `area:` property. Finished projects: set `status: done` and move to `90-Archive/`.
- Teams (work) are Areas.

## Tags and properties

- **Type tags** (fixed set, in frontmatter `tags:`): `type/daily`, `type/project`, `type/area`, `type/topic`, `type/person`, `type/meeting`, `type/review`, `type/decision`, `type/idea`, `type/research`, `type/reference`. Don't add new `type/` tags without asking.
- **Topics are links, not tags**: prefer `[[Topic]]` over `#topic`.
- **Properties — same rules in every note:**
  - Every note has `tags` (first) and `created` (last, `YYYY-MM-DD`, the day the note was made). No other "made on" names (`date`, `created_at`, …).
  - `date` only where the note is *about* a day that can differ from `created` — Meeting and Decision. Daily and weekly notes use `created`; their filename is the day.
  - All dates `YYYY-MM-DD`. Links are quoted wikilinks: `area: "[[Finance]]"`. Multiple values are YAML lists: `attendees: ["[[Jane Doe]]", "[[Sam Lee]]"]`.
  - Lowercase names; plural only for lists (`tags`, `attendees`).
- **Project:** `status` (`active` | `on-hold` | `someday` | `done`; `on-hold` = blocked, `someday` = parked by choice), `area`, `due`.
- **Decision:** `status` (`proposed` | `accepted` | `superseded` | `rejected`), `date` (day decided), `project`, `area`.
- **Research:** `project`. **Meeting:** `date`, `attendees`, `project`. **Person:** `company`, `role`.
- `date` = the day a note is *about* (meeting held, decision made); only those two use it.

## Templates (`99-Templates/`)

`Daily note`, `Weekly review`, `Project`, `Area`, `Topic`, `Person`, `Meeting`, `Decision`, `Research`, `Idea`. They use **core Templates syntax** (`{{title}}`, `{{date:YYYY-MM-DD}}`) so they work even where community plugins are blocked — don't convert them to Templater `<% %>` syntax. Insert them with the core **Templates** command, not Templater (Templater leaves `{{…}}` unfilled). Inside Tasks queries, use Tasks placeholders like `{{query.file.filenameWithoutExtension}}` rather than `{{title}}`, so queries keep working whichever way the note was created or if it's renamed. When creating a note by hand, follow the matching template's frontmatter and headings, filling in real values.

## How to help

- Primary job: help capture, develop, organize, and connect ideas — not write software.
- When capturing an idea, preserve the user's wording and intent; tidy formatting, don't rewrite the substance.
- Prefer appending to or linking an existing note over creating a near-duplicate. Search the vault first.
- Keep notes concise and scannable: headings, short bullets, checklists.
- Never delete or bulk-restructure notes without confirming first.
- `.obsidian/` is Obsidian app config. **Do not edit** unless explicitly asked.

## Obsidian conventions

- **Links:** wikilinks `[[Note Name]]` (no `.md`); `[[Note Name#Heading]]`; `[[Note Name|alias]]`. Link people, topics, areas, and projects liberally — links are the primary organizing tool.
- **File names:** human-readable titles with spaces. Avoid `# ^ [ ] | \ /` and `:`.
- Dates: ISO `YYYY-MM-DD`.

## Plugins in use

- **Tasks** — checklist items with emoji metadata:
  - `- [ ] Task` / `- [x] Task ✅ 2026-11-22` (done date added on completion)
  - Due `📅 YYYY-MM-DD`, scheduled `⏳ YYYY-MM-DD`, start `🛫 YYYY-MM-DD`
  - Priority `⏫` high, `🔼` medium, `🔽` low; recurrence `🔁 every week`
  - Dates must be `YYYY-MM-DD` or the plugin won't parse them.
- **Who owes what** (GTD-style). Plain task = mine. Always link the person.

  ```
  - [ ] Draft budget 📅 2026-12-05                                   ← mine
  - [ ] #promised Send deck to [[Jane Doe]] 📅 2026-12-03            ← I owe them
  - [ ] #waiting [[Jane Doe]] budget figures ⏳ 2026-12-04 📅 2026-12-08  ← they owe me
  - [ ] #agenda [[Jane Doe]] Ask about Q1 headcount                  ← raise next time
  ```
  - On `#waiting`: ⏳ = when I follow up, 📅 = their deadline.
  - Person notes, Home, and the Weekly review collect these by tag + person link.
- **Surface, don't overwhelm:** Daily note = today; Home = this week (capped list, everything else in folded callouts); Weekly review = full lists. Keep new queries in that layering — add to a folded callout rather than a new open section.
- **Dataview** — queries in ```` ```dataview ```` blocks; `FROM [[]]` means "notes linking to this note".
- **Templater** — installed, but templates use core syntax (see above).
- Core: Daily notes, Templates, Canvas, Bases, Bookmarks, Sync. Attachments save to `01-Inbox/attachments/`.
