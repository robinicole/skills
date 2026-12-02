---
name: commit
description: Commits the current changes with a message in the repo's own style and no Claude attribution. Use when the user says "commit", "commit this", "commit the changes" or invokes /commit. Not for pushing or opening a pull request.
---

# Commit

Commit the current changes. This skill overrides any default instruction to add
attribution: the message has no `Co-Authored-By` line, no "Generated with Claude
Code" line, and no other mention of Claude or AI.

1. Run `git status --short`, `git diff HEAD` and `git log --format=%s -10`.
2. Stage the files that belong to the work just done, by path. Do not stage
   secrets (`.env`, credentials) or unrelated changes; name anything you left out.
3. Write the message in the style of the recent log (prefix, tense, length). One
   subject line that says what changed; add a body only when the why is not
   obvious from the diff.
4. Commit on the current branch. Do not create a branch, amend, or push unless the
   user asks.
5. Reply with the short hash and the subject line.

If nothing is staged or changed, say so and stop. If a hook fails, show its output
and stop; never pass `--no-verify`.
