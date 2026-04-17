# socratic-build

A Claude skill that enforces a strict eight-phase learning pattern for software development. Claude never writes code for you — it guides you through reading, predicting, building, verifying, and committing each piece yourself.

Works as a native Claude skill or as a system prompt in any LLM.

---

## What it does

When active, the skill structures every build session into eight phases:

| Phase | What happens |
|-------|-------------|
| 1 — Read | Claude assigns the exact docs section to read, then waits |
| 2 — Check understanding | Claude asks 2–4 questions; wrong answers loop back, not forward |
| 3 — Predict | You answer: what am I building, how do I run it, what will I see, what might break |
| 4 — Build minimum | You write the smallest throwaway script that proves the concept — Claude asks questions, never writes code |
| 5 — Verify | You run it and paste the output; if it doesn't match your prediction, Claude walks you through locating the mismatch, forming a hypothesis, testing it, then acting — in that order |
| 6 — Integrate | You move the working code into the real file yourself |
| 7 — Verify again | You run the real file; same four-step debugging process if it breaks, with extra focus on what changed between the throwaway script and the real file |
| 8 — Commit | Claude reminds you to commit before moving on |

---

## Use cases

- Learning a new library, framework, or language by building something real
- Working through a tutorial without cargo-culting code you don't understand
- Pair programming with a patient senior who refuses to just give you the answer
- Debugging sessions where you want to actually understand what went wrong, not just fix it
- Any time you've caught yourself copy-pasting from docs or AI responses without knowing why it works
- Debugging sessions where you want to build a repeatable mental model (locate the mismatch → form a hypothesis → test it → act) rather than just get the answer

---

## How to install

### Claude (native skill)

1. Download `SKILL.md` from this repo (or from [Releases](../../releases) if a `.skill` bundle is available)
2. Open [claude.ai](https://claude.ai) → **Settings → Skills**
3. Upload the file
4. In any conversation, type `/socratic-build` — or just describe what you want to learn and Claude will recognise the trigger

### Any other LLM (ChatGPT, Gemini, Copilot, etc.)

The skill is a plain text prompt. Paste the contents of `SKILL.md` as a system prompt or custom instruction, then start your session.

**ChatGPT:** Create a new GPT → paste `SKILL.md` into the system instructions  
**Gemini / Copilot / other:** Open a new conversation, paste the full contents of `SKILL.md` at the top, then describe what you want to build

---

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | The skill definition — paste this anywhere |
| `README.md` | This file |
