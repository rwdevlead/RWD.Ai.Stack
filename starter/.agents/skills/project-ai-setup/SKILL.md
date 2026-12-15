---
name: project-ai-setup
description: Initialize a target repository for project-owned AI instructions, memory, decisions, and handoffs using the shared .agents framework. Use this when a repository needs a root AGENTS.md, .agents/memory/PROJECT_CONTEXT.md, or .agents/memory/AI_HANDOFF.md.
argument-hint: "[target repository setup scope or notes]"
---

# Project AI Setup Skill

Use this skill when the user asks to set up a repository so AI agents can read and use project-owned `.agents` guidance, memory, decisions, and handoffs.

This skill creates the initial project AI operating surface. It must inspect the repository before writing project-specific facts.

## Required References

Before making changes, read (checking `.agents/` in the target repo first, and falling back to `../../standards/` and `../../templates/` from this plugin when not present in the repo):

- `AGENTS.md` (root, if present)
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

## Required Workflow

Follow these phases in order.

### Phase 1: Discover Repository

Inspect repository files before writing:

- Existing root `AGENTS.md`
- Existing `.agents/` directory structure
- `README.md`
- Solution, project, package, or manifest files
- Source and test folders
- Infrastructure-as-Code (IaC) folders or files (`iac/`, Terraform `*.tf`, Ansible `playbooks/`, `roles/`, `inventories/`, `iac/shared/infrastructure.yml`)
- CI and build/test configuration
- Static analysis / SAST configuration (`.github/workflows/codeql*.yml`, `.semgrep*`, `sonar-project.properties`, `.bandit`, `checkov`, or security CI jobs)

Do not infer durable facts from naming alone when repository files can verify them.

If no static analysis / SAST configuration is detected, offer the user three choices and follow their response before finishing setup:
1. **Add now:** Scaffold a starter workflow/config (e.g., `.github/workflows/codeql.yml` tailored to the detected stack).
2. **Add to TODO list:** Add a follow-up item to `TODO.md` (create `TODO.md` if needed).
3. **Ignore:** Skip adding SAST tooling and record `None configured` in `PROJECT_CONTEXT.md`.

### Phase 2: Determine Needed Files

Decide which project-owned files are missing or stale:

- Root `AGENTS.md`
- `.agents/memory/PROJECT_CONTEXT.md`
- `.agents/memory/AI_HANDOFF.md` (only if active session continuation state exists)
- `.github/pull_request_template.md` (optional, if the repository uses GitHub PR templates)

Create only the project-owned files needed for the requested setup. When running from the `rwd-ai-stack` plugin, do **not** copy `.agents/skills/`, `.agents/standards/`, or `.agents/templates/` into the target repository—the plugin supplies them globally.

### Phase 3: Create Or Update Root Instructions

Create or update root `AGENTS.md` using standard RWD.Ai.Stack agent guidance principles.

Replace placeholders with verified project facts.

Keep root `AGENTS.md` concise and project-specific. It should tell future AI agents:

- What the repository is
- Where source, tests, and entry points live
- Which commands and conventions are verified
- Which `.agents/standards/` are mandatory (always include the 6 core software standards; conditionally wire `ansible-standards.md`, `terraform-standards.md`, `shared-config-standards.md`, and the IaC skills `/new-ansible-role`, `/new-terraform-module`, `/add-infra-host`, `/secrets-audit` **only** when `iac/`, Terraform, or Ansible files are present in the repository)
- How to use project memory (`.agents/memory/`)

If an existing root `AGENTS.md` is present, preserve valid project-specific guidance and merge in missing shared-framework requirements.

### Phase 4: Create Or Update Project Context Memory

Use `context-template.md` (from `.agents/templates/` or this plugin's `../../templates/`) for `.agents/memory/PROJECT_CONTEXT.md`.

Record only durable verified facts:

- Project Overview & Purpose
- Technical Stack & Dependencies
- Architecture & Core Patterns
- Domain & Data Concepts
- Constraints & Non-Goals
- Architecture & Milestone Log

Put unverified items under `Assumptions To Verify`.

Do not store secrets, credentials, tokens, personal preferences, chat transcript content, or temporary task state.

### Phase 5: Create Active Handoff (If Applicable)

Use `handoff-template.md` (from `.agents/templates/` or this plugin's `../../templates/`) for `.agents/memory/AI_HANDOFF.md` only if active continuation state remains after setup.

Do not create a handoff for completed, self-contained setup tasks.

### Phase 6: Validate

Validate:

- File references are accurate.
- Markdown formatting is clean and readable.
- Root `AGENTS.md` and `.agents/` rules do not contradict each other.
- Context entries distinguish verified facts from assumptions.
- No secrets or machine-specific private paths were added.

### Phase 7: Report

End with a concise report:

- Files created or updated
- Durable facts recorded
- Assumptions requiring verification
- Validation performed
- Recommended next step

## Stop Conditions

Stop and ask the user before proceeding when:

- Existing project instructions conflict with the shared framework and the correct behavior is unclear.
- A durable fact cannot be verified but would materially affect setup.
- A requested memory entry would include sensitive information.

When stopping, provide the smallest useful set of options.

## Success Criteria

The task is complete only when:

- The repository was inspected.
- Required project AI files were created or updated.
- Root `AGENTS.md` is project-specific and references `.agents/` standards.
- Project memory contains only durable verified facts or clearly marked assumptions.
- Validation was performed and reported.
