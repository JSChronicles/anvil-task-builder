# Anvil Task Builder

An agent skill for building and maintaining tasks, providers, workflows, and
extensions for [Anvil](https://github.com/JSChronicles/anvil) across its Python
and Rust engines.

<!-- PROJECT SHIELDS -->
[![Skills][skills-badge]][skills-url]


<!-- PROJECT LOGO -->
<br />
<div align="center">
  <img src="images/logo.png" alt="Logo" width="80" height="80">

  <p align="center">
    <a href="https://github.com/JSChronicles/anvil-task-builder"><strong>Explore the docs »</strong></a>
    <br />
    <a href="https://github.com/JSChronicles/anvil-task-builder/issues/new?labels=Bug%2CNeeds+Triage&projects=&template=bug.yaml&title=%5BBUG%5D+%3Ctitle%3E">Report Bug</a>
    ·
    <a href="https://github.com/JSChronicles/anvil-task-builder/issues/new?labels=enhancement%2Cfeature+request&projects=&template=feature.yaml&title=%5BFEATURE%5D%3A+">Request Feature</a>
  </p>
</div>

## Included skill

- [anvil-task-builder](skills/anvil-task-builder/SKILL.md)

The skill covers task registration, provider lifecycle and scope, dry-run
behavior, result and action contracts, native Rust dispatch, executable task
plugins, YAML validation, and SARIF-compatible detection tasks.

Install [Anvil task builder](https://github.com/JSChronicles/anvil-task-builder)
alongside Anvil Task Builder for general language and infrastructure guidance.

## Codex CLI and ChatGPT desktop app

Add the marketplace:

~~~console
codex plugin marketplace add JSChronicles/anvil-task-builder --ref main
~~~

Open the plugin directory, select **Anvil Task Builder**, and install the plugin.
Start a new chat after installation or an upgrade.

Refresh the marketplace with:

~~~console
codex plugin marketplace upgrade anvil-task-builder
~~~

## Claude Code

~~~text
/plugin marketplace add JSChronicles/anvil-task-builder
/plugin install anvil-task-builder@anvil-task-builder
~~~

Start a new Claude Code session after installation or an upgrade.

## Other agents

Agents supporting the Agent Skills layout can install the
skills/anvil-task-builder/ directory at project or user scope.

## Contributing

Keep the skill aligned with Anvil's runtime contracts. Put detailed,
conditional guidance in references and link them from the skill entry point.

Run the validator and its tests before opening a pull request:

~~~console
uv run scripts/validate_skills.py
uv run --with PyYAML==6.0.3 python -B -m unittest discover --start-directory tests --verbose
~~~

The initial package and skill versions are 0.1.0. Create the baseline v0.1.0
tag on the initial release commit before enabling the semantic-release workflow.

See the [contributing guide](docs/CONTRIBUTING.md).

<!-- MARKDOWN LINKS & IMAGES -->
[skills-badge]: https://img.shields.io/github/directory-file-count/JSChronicles/anvil-task-builder/skills?type=dir&label=skills&color=brightgreen
[skills-url]: skills/
