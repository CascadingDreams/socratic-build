# scaffold-claude-skills-repo

A prompt-based skill that scaffolds a public GitHub repository for a personal collection of Claude skills — folder structure, README, `.gitignore`, and an initial git commit. Ready to use in Claude or any other LLM.

---

## What it does

When you invoke this skill, the LLM will:

1. Ask you for a repo name and target directory
2. Create the folder structure (`README.md`, `.gitignore`, `skills/.gitkeep`)
3. Write a README that covers what the repo is, how to install skills, and a contributing guide
4. Write a `.gitignore` covering common OS and editor noise
5. Run `git init` and make an initial commit
6. Stop there — you handle the remote and push yourself

---

## Use cases

- You're starting a personal library of Claude skills and want a clean, documented repo in one step
- You want a consistent starting point for any skills collection without copying boilerplate by hand
- You're teaching someone how to set up a Claude skills repo and want a repeatable process

---

## How to use

### Claude (native skill)

1. Download `SKILL.md` from this repo (or from [Releases](../../releases) if a `.skill` bundle is available)
2. Open [claude.ai](https://claude.ai) → **Settings → Skills**
3. Upload the file
4. In any conversation, type `/scaffold-claude-skills-repo`

### Any other LLM (ChatGPT, Gemini, Copilot, etc.)

The skill is just a structured prompt — paste the contents of `SKILL.md` as a system prompt or custom instruction, then ask the model to run it.

**ChatGPT:** Create a new GPT → paste `SKILL.md` into the system instructions  
**Gemini / Copilot / other:** Open a new conversation, paste the full contents of `SKILL.md` at the top, then say "run the skill"

No tooling required — it works anywhere you can supply a system prompt.

---

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | The skill definition — instructions the LLM follows when invoked |
| `README.md` | This file |
| `.gitignore` | OS and editor noise |

---

## Contributing

Issues and PRs welcome. If you improve the scaffolded output (different README structure, extra files, better `.gitignore` entries), open a PR against `SKILL.md`.
