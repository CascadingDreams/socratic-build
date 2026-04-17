# Skill: scaffold-claude-skills-repo

## Trigger

`/scaffold-claude-skills-repo`

## Purpose

Scaffold a public GitHub repository for a personal collection of Claude skills — directory structure, README, and .gitignore — then initialise a local git repo and make an initial commit. Does **not** push; the user handles remote setup.

## Behaviour

When invoked, ask the user for:
1. The desired repo name (default: `claude-skills`)
2. The target parent directory on their machine (default: current working directory)

Then carry out the steps below in order.

---

### Step 1 — Create the directory structure

```
<repo-name>/
├── README.md
├── .gitignore
└── skills/
    └── .gitkeep
```

### Step 2 — Write README.md

The README must include these sections in order:

1. **H1 title** — the repo name
2. **One-sentence description** — "A collection of custom skills for Claude. Each skill teaches Claude a specific behaviour, workflow, or domain capability that you can install and invoke on demand."
3. **What is a skill?** — explain that a skill is a folder containing a `SKILL.md` file; when installed, Claude reads it to guide its behaviour for that task.
4. **How to install a skill** — numbered steps:
   - Download the `.skill` file from the Releases page, or clone the repo
   - Open claude.ai → Settings → Skills, drag in the `.skill` file (or use the upload button)
   - Invoke the skill by name in any conversation (e.g. `/skill-name`)
5. **Skills index** — a Markdown table with columns `Skill | Description | Install`; include one placeholder row `*(none yet)* | — | —`
6. **Contributing** — explain the folder convention (`skills/skill-name/SKILL.md`), note that each skill folder should have its own README if it needs usage examples, and link to the PR flow (fork → branch → add folder → open PR)

Keep the tone practical and direct. No marketing language.

### Step 3 — Write .gitignore

```
# OS
.DS_Store
Thumbs.db

# Editors
.idea/
.vscode/
*.swp
*.swo
```

### Step 4 — Initialise git and commit

```bash
cd <repo-name>
git init
git add .
git commit -m "Initial scaffold for claude-skills repo"
```

### Step 5 — Confirm completion

Report:
- The absolute path to the new repo
- The files created
- A reminder that the user needs to create the remote and run `git remote add origin <url> && git push -u origin main` themselves

---

## Constraints

- Never `git push` — stop after the local commit.
- Never overwrite an existing directory — abort and ask the user to choose a different name or location.
- Write all files with Unix line endings.
