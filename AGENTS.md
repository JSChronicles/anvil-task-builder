# Agent Instructions

This repository is the canonical source for the Anvil Task Builder plugin.

Use [skills/anvil-task-builder/SKILL.md](skills/anvil-task-builder/SKILL.md)
for Anvil task, provider, workflow, and runtime guidance when reviewing or
changing the skill's technical instructions.

Use the Coding Best Practices plugin's agent-skill-authoring-best-practices
skill when creating, editing, or reviewing skills. Use python-best-practices
for Python and github-actions-best-practices for GitHub Actions and Dependabot.

## Repository Rules

- Keep canonical skill content under skills/anvil-task-builder/.
- Keep runtime contracts and examples aligned with [Anvil](https://github.com/JSChronicles/anvil).
- Product manifests must expose the canonical skills directory.
- Increment the skill version when its behavior or resources change.
- Keep package versions and descriptions synchronized across plugin manifests.
- Use Conventional Commits for semantic releases.

## Validation

After changing the skill or plugin metadata, run:

~~~console
uv run scripts/validate_skills.py
uv run --with PyYAML==6.0.3 python -B -m unittest discover --start-directory tests --verbose
git diff --check
~~~

After changing workflow or action dependencies, also run:

~~~console
gh actions-lock
gh actions-lock --verify-local
~~~

Review generated action lockfile changes and report any validation that could
not be run.
