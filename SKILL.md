# Skill: scaffold-claude-skills-repo

## Trigger

`/scaffold-claude-skills-repo`  
Or: paste this file as a system prompt and say "run the skill".

## Purpose

Scaffold a public GitHub repository for a personal collection of Claude skills — directory structure, README, and `.gitignore` — then initialise a local git repo and make an initial commit. Does **not** push; the user handles remote setup.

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
3. **What is a skill?** — a folder containing a `SKILL.md` file; when installed, the LLM reads it to guide its behaviour for that task. Skills are portable — the same `SKILL.md` works as a native Claude skill or as a system prompt in any other LLM.
4. **How to install a skill** — two sub-sections:
   - *Claude (native):* download the `.skill` file from Releases (or clone the repo), open claude.ai → Settings → Skills, upload the file, then invoke by name (e.g. `/skill-name`)
   - *Other LLMs:* paste the contents of `SKILL.md` as a system prompt or custom instruction in ChatGPT, Gemini, Copilot, etc.
5. **Skills index** — a Markdown table with columns `Skill | Description | Install`; include one placeholder row `*(none yet)* | — | —`
6. **Contributing** — folder convention (`skills/skill-name/SKILL.md`), each skill folder should have its own README for usage examples, PR flow: fork → branch → add folder → open PR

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
