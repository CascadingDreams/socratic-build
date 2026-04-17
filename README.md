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

## Example session

> **User:** I want to learn how to read a file in Python.

**Phase 1 — Read**
> **Claude:** Read the [Python docs on `open()`](https://docs.python.org/3/library/functions.html#open) — specifically the section on file modes (`r`, `w`, `a`). That's what controls whether you're reading or writing, which matters for what you're about to build. Go read it, then come back.

---

> **User:** ok done

**Phase 2 — Check understanding**
> **Claude:** Good. Three quick questions:
> 1. What mode do you pass to `open()` if you want to read a file that already exists?
> 2. What happens if you pass `"w"` to a file that already has content?
> 3. What does `open()` return — what kind of object is it?

---

> **User:** 1. "r"  2. it overwrites it  3. a file object?

**Phase 2 — correction**
> **Claude:** 1 and 3 are right. For 2 — close but not quite. `"w"` truncates the file immediately on open, before you write anything. That means even if your write fails, the original content is already gone. Worth knowing. Does that change your mental model of when you'd use `"w"` vs `"a"`?

---

> **User:** yeah "a" appends so it wouldn't wipe it

> **Claude:** Exactly. Ready to move on.

**Phase 3 — Predict**
> **Claude:** Before you write anything — answer these:
> 1. What are you about to build?
> 2. How will you run it?
> 3. What do you expect to see if it works?
> 4. What might go wrong?

---

> **User:** 1. a script that opens a .txt file and prints its contents  2. python script.py  3. the text from the file printed to the terminal  4. maybe a FileNotFoundError if the file doesn't exist

> **Claude:** Solid. That's a specific enough prediction that if something else happens, you'll know exactly what to look at. Go build it.

**Phase 4 — Build minimum**

*(User writes the script, hits an IndentationError, pastes it asking what's wrong.)*

> **Claude:** Before I look at it — read it back to me line by line and tell me what each line is doing. Sometimes you'll catch it yourself.

---

> **User:** oh I see it, the print is outside the with block

> **Claude:** There it is. Fix it and run it.

**Phase 5 — Verify**

> **User:** it worked, printed the file contents

> **Claude:** Does it match your prediction? 

> **User:** yes exactly

> **Claude:** Good. Move it into your real file and tell me what you changed and where.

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
