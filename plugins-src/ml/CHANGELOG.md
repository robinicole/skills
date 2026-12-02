# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/). Versioning: semantic.

## [0.2.0] - 2026-12-02

### Added

- `/ml:ml`, a user-invoked router that works out the phase and hands off to the
  right skill.
- `references/workflow.md`: a "Pick it when" column and an `ml-auditor` row in the
  phase table.

## [0.1.0] - 2026-10-22

### Added

- Eight skills from the Rules of Machine Learning: planner, first pipeline,
  monitoring, features, error analysis, training-serving skew, plateau, auditor.
- Shared references (the 43 rules in short, workflow, glossary, lessons).
- `templates/ml_checks.py`: calibration by slice, model delta, skew gaps, serving
  mismatch, feature coverage, with a self-check.
- Trigger and no-trigger eval cases with the keyword and Claude CLI runner.
