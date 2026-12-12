# brain-vault-template

A plain-Markdown folder skeleton for a shared "second brain" that both you and your AI agents (Claude Code, Codex, Cursor, etc.) can read and write. It works as an [Obsidian](https://obsidian.md) vault, but any editor and any agent that reads files can use it.

This repo contains **structure and templates only**: no content, no agent orchestration rules. Copy it, then write your own rules on top.

Tiếng Việt: [README.vi.md](README.vi.md)

## Why

Chat history disappears; agents start every session blank. A small, predictable folder layout lets any agent answer three questions quickly:

1. What is going on in this project right now? → `STATE.md`
2. What has already been decided? → `decisions/`
3. What do we know that is worth keeping? → `notes/`

## Layout

```
vault/
├── Home.md                  dashboard (Obsidian Bases views)
├── inbox/                   unsorted ideas and requests, triaged later
├── projects/
│   └── <project-slug>/
│       ├── STATE.md         current snapshot, ≤ 40 lines
│       ├── tasks/           1 file = 1 task = 1 conversation thread
│       ├── decisions/       1 file = 1 decision
│       ├── notes/           long-lived knowledge
│       │   └── entities/    one page per client, partner, person or product
│       └── log/             append-only activity log, one file per month
│                            (create YYYY-MM.md on the first entry)
├── archive/                 read-only storage for retired material
└── _meta/
    ├── brain.base           dashboard queries (Obsidian Bases)
    └── templates/           task, decision, note, inbox, state, entity
                             (templates/vi/ = Vietnamese headings)
```

Heavy or regenerable files (images, video, PDFs, datasets, builds, `node_modules`) do **not** go in the vault. Keep them in a separate folder such as `brain-files/projects/<slug>/{artifacts,external,scratch}/`, and refer to them by that relative form (`brain-files/projects/acme/artifacts/logo-v2.png`). Each machine decides where `brain-files/` lives. When you switch machines, keep the reference as written and resolve it from that machine's `brain-files/` folder. Sharing a note then never leaks local usernames or folder names.

## Conventions

| Topic | Rule |
|---|---|
| File name = ID | `YYYY-MM-DD-slug.md` for tasks, decisions, inbox items and dated notes. Living notes (pricing, checklists) use a plain name and get overwritten when stale. |
| Links | Dated files: `[[YYYY-MM-DD-slug]]` as long as that name is unique in the vault. Everything else, and any dated name that could collide (same slug in two projects): full path from the vault root, e.g. `[[projects/acme/notes/pricing\|pricing]]`. Plain names can silently point to the wrong file. |
| Frontmatter | Keys and values in English (they drive the dashboard). Body text in any language. |
| Time | One fixed time zone. Frontmatter `YYYY-MM-DDTHH:mm`, body `YYYY-MM-DD HH:mm`. |
| Identity | `by:` / `from:` use `<tool>@<where>`, e.g. `claude-code@main`, `codex@feature-x`, `human`. |
| Append-only | Task `## Thread` and `log/` are append-only. Never rewrite someone else's line. |
| Nothing is deleted | Abandoned task → `status: dropped`. Old decision → `status: superseded` + `superseded_by`. Triaged inbox items move to `archive/`. |
| Facts vs. judgments | A fact has a source. A judgment is your own inference: put it under `## Judgments` with confidence (`high`/`medium`/`low`), last-checked date and basis. Only a human-confirmed choice becomes a decision. |
| No secrets | Never store tokens, passwords, account numbers or ID documents. |

### Task status

```
todo → doing ⇄ needs-reply / blocked → review → done
                                              ↘ dropped
```

- `needs-reply` and `blocked` require `waiting_on` (who must answer or unblock). Use the exact value `human` when it is waiting on you: that is what puts it in the **Waiting on me** view; any other value shows under **Waiting on others**.
- Whoever does the work stops at `review` and pastes real verification output in `## Result`. A human (or whoever you designate) sets `done`.

### Log line

```
YYYY-MM-DD HH:mm | <identity> | [[task]] | <new status> | <one-sentence result>
```

`[[task]]` follows the link rule above.

## Getting started

1. Copy `vault/` to where you want your notes and open it as an Obsidian vault (Settings → Core plugins → enable **Bases** and **Templates**; set the template folder to `_meta/templates`).
2. Rename `projects/example-project/` to your first project slug, e.g. `acme`.
3. In `projects/acme/STATE.md`, change `project: example-project` to `project: acme` and fill in the current goal.
4. Create your first task: a new file `projects/acme/tasks/YYYY-MM-DD-first-task.md` from the `task` template, with `project: acme`, `status: todo`, and real `created`/`updated` timestamps. Open `Home.md`: it should appear under **Active**.
5. Write a short rules file for your agents (e.g. `AGENTS.md` / `CLAUDE.md` at the vault root) that says what they may read, what they may write, and that they must use these templates. This repo deliberately does not ship one: rules depend on your tools and team.

## License

MIT, see [LICENSE](LICENSE).
