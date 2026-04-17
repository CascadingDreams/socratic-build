# claude-skills

A collection of custom skills for [Claude](https://claude.ai). Each skill teaches Claude a specific behaviour, workflow, or domain capability that you can install and invoke on demand.

---

## What is a skill?

A skill is a folder containing a `SKILL.md` file. When installed, Claude reads that file to understand how to behave when the skill is invoked — what steps to follow, what tools to use, what output to produce. Skills are a lightweight way to extend Claude without writing code.

---

## How to install a skill

1. **Download** — grab the `.skill` file for the skill you want from the [Releases](../../releases) page, or clone this repo and navigate to the skill folder directly.
2. **Install** — open [claude.ai](https://claude.ai), go to **Settings → Skills**, and drag the `.skill` file into the skills panel (or use the upload button).
3. **Use** — invoke the skill by name in any conversation (e.g. `/skill-name`).

---

## Skills index

| Skill | Description | Install |
|-------|-------------|---------|
| [scaffold-claude-skills-repo](skills/scaffold-claude-skills-repo/) | Scaffolds a public GitHub repo for a Claude skills collection (structure, README, .gitignore, initial commit) | — |

---

## Contributing

Contributions are welcome. To add a skill:

1. Fork the repo and create a branch.
2. Add a folder under `skills/` named after your skill (use lowercase kebab-case, e.g. `skills/my-skill/`).
3. Inside the folder, create a `SKILL.md` that describes the skill's purpose, trigger phrase, and step-by-step behaviour Claude should follow.
4. Add a `README.md` to the folder if the skill needs usage examples, configuration notes, or screenshots.
5. Add a row to the skills index table above.
6. Open a pull request.

### Folder convention

```
skills/
└── my-skill/
    ├── SKILL.md      # required — the skill definition Claude reads
    └── README.md     # recommended — human-readable usage guide
```

`SKILL.md` should be written as a clear instruction set for Claude, not as user-facing documentation. Think of it as a system prompt scoped to a single task.
