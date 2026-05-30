# Hermes Superpowers Skills

This repository is a Hermes-oriented copy of the `skills/` tree from Superpowers. It intentionally contains the skill files and their support material, not the full upstream plugin distribution.

## Source

- Upstream repository: https://github.com/obra/superpowers
- Compared upstream commit: `6fd4507659784c351abbd2bc264c7162cfd386dc`
- Upstream commit date: 2026-05-29
- Comparison scope: this repository root against upstream `skills/`

## What Changed

- Reorganized support files into Hermes-discoverable `templates/`, `references/`, and `scripts/` directories.
- Added Hermes Agent tool mappings for `skill_view`, `todo`, `delegate_task`, and background `terminal` usage.
- Updated subagent workflows to use Hermes `delegate_task`, leave changes for controller verification by default, include untracked files in review surfaces, and route `NEEDS_CONTEXT` or `BLOCKED` states back through the controller.
- Added subagent orchestration references for context budgets, gate taxonomy, multi-phase gates, and Linear issue implementation patterns.
- Adjusted cross-platform wording away from Claude-only terminology and updated support-file paths after the layout move.

The original Superpowers project is MIT licensed. The upstream license is included in this repository.
