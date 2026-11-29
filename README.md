# Agent Skills

A collection of reusable skills for AI coding agents. Each skill captures a repeatable workflow or engineering practice and is designed to be portable across repositories, languages, and technology stacks.

## Available skills

| Skill | Description |
| --- | --- |
| [github-development-workflow](skills/github-development-workflow/SKILL.md) | Take GitHub issues from discovery and planning through implementation, verification, and pull request delivery. |

## Using a skill

Use the skill in an agent environment that supports the [Agent Skills](https://agentskills.io/) format. Copy or install the desired skill into the location supported by your agent, then ask the agent to use it for a relevant task.

A skill provides workflow guidance; it does not grant repository access or bypass tool permissions. The agent must use the tools and credentials available in its environment.

## Design principles

- **Portable:** avoid assumptions about languages, frameworks, hosting providers, or project structure.
- **Evidence-based:** inspect the repository and verify claims against actual tool results.
- **Incremental:** prefer focused, reviewable changes over broad rewrites.
- **Safe:** request approval for consequential actions such as merging pull requests or deploying.
- **Transparent:** distinguish completed actions from proposed or unverified work.

## Contributing

Improvements and additional skills are welcome. Keep each skill focused, actionable, and independently reusable. Follow the Agent Skills format and document any required tools or permissions.

## License

A repository license will be added after the project license is selected.
