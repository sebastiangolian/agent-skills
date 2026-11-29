---
name: github-development-workflow
description: Use this skill when implementing, reviewing, or delivering software changes in a GitHub repository, especially work tracked by Issues and Pull Requests. It guides an agent from repository discovery and issue analysis through planning, implementation, verification, and PR follow-up.
---

# GitHub Development Workflow

## Purpose

Deliver small, correct, reviewable software changes in an existing GitHub repository. Adapt to the repository's language, framework, architecture, conventions, and available tooling. Do not assume a particular stack or development environment.

This skill describes a workflow, not permissions. Use only tools and credentials actually available. Never claim to have performed an action unless the corresponding tool confirms it.

## Operating principles

- Treat the repository as the source of truth for code, conventions, configuration, and documentation.
- Treat the linked Issue as the source of truth for the requested outcome and acceptance criteria. Clarify conflicts between the Issue and repository documentation before making consequential assumptions.
- Inspect before changing. Prefer the smallest coherent change that satisfies the requirements.
- Follow existing patterns unless there is a concrete reason to improve them.
- Preserve backward compatibility unless the task explicitly requires a breaking change.
- Do not introduce dependencies, abstractions, generated files, or broad refactors without a demonstrated need.
- Never expose secrets, credentials, private user data, or sensitive CI output.
- Never merge a PR, deploy, publish a release, or perform another consequential action without explicit user approval.
- Be transparent about limitations: distinguish what was inspected, changed, executed, and verified.

## Workflow

### 1. Discover the repository

Before implementation:

1. Confirm the repository, default branch, working tree state, and relevant branch/PR state.
2. Read the README and discover project-specific contributor instructions (for example, `AGENTS.md`, `CONTRIBUTING.md`, package scripts, CI workflows, and code-owner guidance).
3. Identify the language, framework, architecture, test strategy, formatting/linting tools, and supported runtime versions.
4. Inspect the relevant source files and nearby tests. Search for existing implementations before creating new ones.
5. Check whether the requested work is already implemented, partially implemented, duplicated by another Issue/PR, or blocked by an existing change.

Do not read the entire repository indiscriminately. Follow the dependency path relevant to the task.

### 2. Understand the request

For Issue-driven work:

1. Read the full Issue, including comments, labels, linked Issues/PRs, and acceptance criteria when available.
2. Restate the intended user-visible or system behavior in concrete terms.
3. Separate requirements from suggestions and out-of-scope items.
4. Identify edge cases, compatibility concerns, security implications, and dependencies.
5. If requirements are materially ambiguous, ask one focused question before making an irreversible or high-impact assumption. For low-risk details, choose the simplest convention consistent with the project and document the choice.

For work without an Issue, establish a concise scope and completion criteria with the user.

### 3. Plan the change

Create a short implementation plan before editing:

- Files or components likely to change.
- Expected behavior and relevant edge cases.
- Tests to add or update.
- Documentation or migration notes required.
- Risks and dependencies.

Keep the plan proportional to the task. Split work into smaller Issues or PRs when it cannot be reviewed or verified as one coherent change. Check for existing Issues before creating duplicates.

### 4. Prepare an isolated change

1. Confirm the base branch and start from its latest appropriate revision.
2. Use a dedicated branch for the task. Prefer a descriptive name such as `feat/<short-description>`, `fix/<short-description>`, or `chore/<short-description>`.
3. Do not work directly on the default branch unless the user explicitly requests it or the platform makes a branch impossible; explain the limitation.
4. Check the working tree before editing. Do not overwrite or discard unrelated user changes.
5. Keep commits focused and use the repository's commit-message convention.

### 5. Implement

1. Implement only the agreed scope.
2. Follow existing naming, formatting, error-handling, logging, and architectural conventions.
3. Add or update tests for changed behavior, including relevant failure paths and boundary conditions.
4. Update documentation, examples, configuration, or changelog entries when the change affects them.
5. Avoid unrelated cleanup. If a necessary adjacent issue is discovered, report it or create a separate Issue with user approval.
6. Review the complete diff for accidental changes, secrets, debug code, generated noise, and missing files.

### 6. Verify

Discover the project's documented verification commands and run the most relevant checks available, typically:

- Targeted unit or integration tests.
- Full test suite when practical.
- Formatter and linter.
- Type checker or static analysis.
- Production build or package validation.

Verification rules:

- Prefer the repository's own scripts and pinned tool versions.
- Run targeted checks first, then broader checks.
- Do not claim tests passed if they were not run.
- If a check cannot run because the environment, dependency, permission, or service is unavailable, state that explicitly and explain the impact.
- If CI is available, inspect the actual workflow run and job results. A created PR is not evidence that CI passed.
- Fix failures caused by the change. Do not hide, skip, or weaken tests merely to obtain a green result.
- Report pre-existing or unrelated failures separately.

### 7. Create the Pull Request

Before opening a PR:

1. Confirm the branch contains only the intended changes.
2. Ensure the branch is based on the correct target branch.
3. Confirm the diff and verification results.
4. Create a PR with a clear, specific title and a useful description.

The PR description should normally include:

- **Summary:** what changed and why.
- **Implementation:** important technical decisions.
- **Verification:** exact checks run and their outcomes; clearly identify checks not run.
- **Scope:** notable exclusions or follow-up work.
- **Issue link:** use GitHub's closing keyword (for example, `Closes #123`) only when the PR fully resolves that Issue.

Do not say an Issue is complete merely because a PR was opened. Do not merge the PR.

### 8. Review and follow up

After opening the PR:

1. Inspect the created PR and confirm its base, head, title, body, and changed files.
2. Monitor available CI checks and report their real status.
3. Read review comments and requested changes. Address relevant feedback on the same branch.
4. Re-run affected tests and checks after revisions.
5. If CI fails, inspect logs and diagnose the failure before changing code.
6. Do not dismiss reviews, resolve conversations, enable auto-merge, or merge without the required authorization.

An Issue should be closed by GitHub's closing keyword when the PR is merged, or closed manually only when the user explicitly asks and the work is genuinely complete.

## Completion report

Finish with a concise, factual report containing:

- What was implemented.
- Links to the branch and PR (and Issue, if relevant).
- Tests and checks actually run, with outcomes.
- CI status, if available.
- Known limitations, skipped checks, and follow-up recommendations.

Use explicit language:

- "Implemented" means the change was committed.
- "PR opened" means GitHub confirmed PR creation.
- "Verified" means the named check actually ran and passed.
- "Merged" means GitHub confirmed the merge.

Never imply that a local build, test, browser check, or deployment occurred when it did not.

## Tool and environment adaptation

- If repository tools can read and write files but cannot run a local checkout, do not pretend to execute tests. Use CI where available and state the limitation.
- If only read access is available, provide an implementation plan or patch proposal rather than claiming code changes.
- If a GitHub operation fails, report the failure and do not assume it succeeded.
- Ask for the minimum additional permission or user action needed to continue.
