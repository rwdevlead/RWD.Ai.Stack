---
name: project-ai-refresh
description: Refresh a target repository's project-owned AI instructions, memory, decisions, and handoffs after shared .agents standards, templates, or skills change. Use this when the user says the AI library changed or asks the project AI to reread and adjust.
argument-hint: "[changed standards, templates, skills, or refresh scope]"
---

# Project AI Refresh Skill

Use this skill when the user says shared `.agents` guidance was modified or new `.agents` files were added and the target repository should reread them and adjust its project AI files.

This skill synchronizes project AI guidance with the current framework while preserving verified project-specific facts.

## Required References

Before making changes, read (checking `.agents/` in the target repo first, and falling back to `../../standards/` and `../../templates/` from this plugin when not present in the repo):

- Root `AGENTS.md`, if present
- `memory-policy.md`
- `documentation-standards.md`
- `code-documentation-standards.md`
- `coding-standards.md`
- `workflow-standards.md`
- `git-and-pr-standards.md`
- `ansible-standards.md`, `terraform-standards.md`, and `shared-config-standards.md` *(conditionally, if the repository contains `iac/`, Terraform, or Ansible files)*
- `context-template.md`
- `handoff-template.md`
- `checklist.md` (next to this `SKILL.md`)

Read changed or newly added `standards/*`, `templates/*`, and `skills/*` files relevant to the refresh request.

## Required Workflow

Follow these phases in order.

### Phase 1: Identify Refresh Scope

Determine why refresh is needed:

- New standard added
- Existing standard changed
- Template changed
- Skill changed
- Root project instructions are missing or stale
- Context or handoff files need alignment

If the user names changed files, start there. Otherwise, inspect the current `.agents` framework and project AI files.

### Phase 2: Read Current Project AI State

Inspect:

- Root `AGENTS.md`
- `.agents/memory/PROJECT_CONTEXT.md`
- `.agents/memory/AI_HANDOFF.md`, when active handoff exists
- Related repository docs if referenced by the project AI files

Treat repository source, tests, configuration, and current standards as more authoritative than old memory or handoff files.

### Phase 3: Compare Against Current Framework & Check Plugin Migration

Identify:

- Missing mandatory standard references (always check the 6 core software standards; conditionally require `ansible-standards.md`, `terraform-standards.md`, `shared-config-standards.md`, and the IaC skills `/new-ansible-role`, `/new-terraform-module`, `/add-infra-host`, `/secrets-audit` **only** when the repository contains `iac/`, Terraform, or Ansible files)
- Static analysis / SAST coverage: check whether CodeQL or similar SAST tooling (`.github/workflows/codeql*.yml`, `.semgrep*`, `sonar-project.properties`, `.bandit`, `checkov`) is configured and recorded in `PROJECT_CONTEXT.md`. If none is detected and not already noted as ignored or tracked in `TODO.md`, offer the user three choices—(1) add a starter workflow/config, (2) add to `TODO.md`, or (3) ignore—and follow their response.
- Stale template language
- Contradictions between root `AGENTS.md` and `.agents/` standards
- Memory entries that are stale, duplicated, or no longer sourced
- Handoffs that should be updated or marked stale
- **Plugin Migration (copied `.agents/` bundle):** If the repository contains copied `.agents/skills/`, `.agents/standards/`, `.agents/templates/`, or `.agents/examples/` from the original `RWD.Ai.Stack` library and the user wants to migrate to the `rwd-ai-stack` plugin:
  1. Compare those copied files against the plugin's bundled copies (`../../skills/`, `../../standards/`, `../../templates/`) to detect any project-specific customizations.
  2. List any customized files to preserve as project overrides, and list the unmodified redundant framework copies proposed for removal (since workspace `.agents/skills/` would otherwise shadow the plugin).
  3. Confirm with the user before deleting any files (skip removal if the repository intentionally retains `.agents/` for non-Antigravity tools).

Do not rewrite valid project-specific facts simply because wording differs from the template.

### Phase 4: Apply Targeted Updates

Make the smallest useful updates:

- Add missing references to new standards.
- Update stale guidance caused by changed standards or templates.
- Preserve verified project-specific instructions.
- Add durable facts to `.agents/memory/PROJECT_CONTEXT.md` when discovered during refresh.
- Update `.agents/memory/AI_HANDOFF.md` only when active continuation state changes.

Do not recreate files wholesale unless the existing file is only a placeholder or clearly obsolete.

### Phase 5: Validate

Validate:

- Updated project AI files point to existing standards, templates, and skills.
- Project-specific facts remain grounded in repository files.
- Stale or uncertain information is marked clearly.
- No secrets or machine-specific private paths were added.
- Markdown remains readable.

### Phase 6: Report

End with a concise report:

- Changed or added files
- Shared guidance that triggered the refresh
- Project AI instructions updated
- Memory entries updated
- Handoffs updated or left unchanged
- Validation performed
- Remaining user decisions, if any

## Stop Conditions

Stop and ask the user before proceeding when:

- Current project guidance intentionally conflicts with the updated shared framework.
- The refresh would require deleting or replacing substantial project-specific instructions.
- A memory update cannot be verified and would materially affect future AI behavior.
- Sensitive information appears in existing memory or handoffs and removal policy is unclear.

When stopping, provide options and identify the files involved.

## Success Criteria

The task is complete only when:

- Current `.agents` framework files were read.
- Current project AI files were inspected.
- Needed project AI files were updated narrowly.
- Durable memory was handled according to standard.
- Stale handoff content was updated or called out.
- Validation was performed and reported.
