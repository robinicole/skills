---
name: ml
description: Front door to the ml plugin. Works out which phase your ML system is in and hands off to the right ml skill. Invoke with /ml:ml.
disable-model-invocation: true
metadata:
  author: Robin Nicole
  compatibility: No code required.
---

# ML router

Pick the one ml skill that fits and invoke it. Give no ML advice yourself.

1. Read the "Where is the system?" table in `../../references/workflow.md`. It is
   the only routing table; do not keep a second one here.
2. List `docs/ml-plans/*/` if it exists. The files there (see the folder layout in
   `workflow.md`) hint at the phase. They are a hint only: the system may be older
   than the folder.
3. Ask at most two questions, one per turn, and skip any that the user's message
   or the files already answer:
   - Which phase is the system in?
   - What is bothering you right now?
4. Pick the skill from the table. When the user's answer and the files disagree,
   trust the user and say so. When two skills fit, pick the one listed first in the
   table and name the other as the next step.
5. Reply with one line, "Using `<skill>` because <reason>.", then invoke that skill
   with the Skill tool in the same turn.

Out of scope, per `workflow.md`: for time series forecasting invoke
`forecasting:forecast-planner` if it is installed; for the other out-of-scope
topics say so and stop.
