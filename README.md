# RWD.Ai.Stack

**RWD.Ai.Stack** is an agent-agnostic starter kit repository. It provides reusable AI assets—standards, prompt templates, agent skills, memory patterns, and reference examples—that developers copy into software repositories so AI assistants (Google Antigravity, Claude, Cursor, Copilot, Gemini) deliver high-quality, maintainable code.

---

## Architecture Overview

RWD.Ai.Stack uses a **Dual-Layer Repository Structure**:

```text
RWD.Ai.Stack/
├── .antigravity-plugin/
│   └── plugin.json                    # Antigravity plugin manifest
├── README.md                          # Framework documentation for THIS repository
├── AGENTS.md                          # Working rules for AI agents maintaining THIS repo
├── scripts/                           # Helper & validation scripts (init-project.sh, validate-templates.sh)
├── .agents/                           # Agent tools & memory for THIS framework repo
│   ├── memory/                        # Framework context & active session handoff
│   ├── standards/                     # 9 standards (6 core software + 3 IaC: Ansible, Terraform, Shared Config)
│   ├── templates/                     # 8 reusable prompt, commit, PR, and IaC templates
│   ├── skills/                        # 13 agent skills (9 core + 4 IaC)
│   └── examples/                      # Reference examples for few-shot learning
│
└── starter/                           # Starter Kit Bundle to COPY into new projects
    ├── README.md                      # Starter README template for NEW target projects
    ├── AGENTS.md                      # Starter AGENTS.md template for NEW target projects
    └── .agents/                       # Starter .agents/ folder for NEW target projects
        ├── memory/                    # Starter project context & handoff templates
        ├── standards/                 # Starter standards (core software + conditional IaC)
        ├── templates/                 # Starter template fragments
        ├── skills/                    # Starter skills (core software + conditional IaC)
        └── examples/                  # Starter code examples
```

---

## The 5-Folder `.agents/` System

Both this repository and projects bootstrapped with `starter/` use a standardized 5-folder `.agents/` structure:

1. **`memory/`**: Dual-file state system (`PROJECT_CONTEXT.md` for long-term facts, `AI_HANDOFF.md` for active session state).
2. **`standards/`**:
   - **Core Software Standards (6):** `memory-policy.md`, `coding-standards.md`, `documentation-standards.md`, `code-documentation-standards.md`, `workflow-standards.md`, `git-and-pr-standards.md`.
   - **Infrastructure-as-Code Standards (3, wired conditionally when IaC files exist):** `ansible-standards.md`, `terraform-standards.md`, `shared-config-standards.md`.
3. **`templates/`**: 8 reusable markdown fragments (`context-template.md`, `handoff-template.md`, `plan-template.md`, `commit-template.md`, `pull-request-template.md`, `ansible-role-readme-template.md`, `ansible-role-skeleton.md`, `terraform-module-readme-template.md`).
4. **`skills/`**: 13 executable agent skills triggerable via slash commands:
   - **Core Skills (9):** `/handoff`, `/project-ai-setup`, `/project-ai-refresh`, `/review`, `/refactor-code`, `/generate-docs`, `/commit-cleanup`, `/create-pr`, `/security-scan`.
   - **IaC Skills (4):** `/new-ansible-role`, `/new-terraform-module`, `/add-infra-host`, `/secrets-audit`.
5. **`examples/`**: Reference code patterns and implementations for agent few-shot learning.

---

## Quick Start: Using as an Antigravity Plugin

### 1. Install the Plugin (One-Time Setup)

Install `RWD.Ai.Stack` globally so all 13 skills are available in every repository without copying skill files into each project:

```bash
# Install from GitHub
agy plugin install https://github.com/rwdevlead/RWD.Ai.Stack

# Or install from a local clone
agy plugin install /path/to/RWD.Ai.Stack
```

**Optional — Automatic Local Updates via Symlink:**
If you maintain a local clone and want `git pull` or local edits to take effect automatically in new `agy` sessions without re-running `agy plugin install`:

```bash
ln -s /path/to/RWD.Ai.Stack ~/.gemini/config/plugins/rwd-ai-stack
```

### 2. Start a New Project

1. Open `agy` in your new repository.
2. Run `/project-ai-setup`. It inspects the repository and scaffolds only the **project-owned** files not supplied by the plugin (`AGENTS.md`, `.agents/memory/PROJECT_CONTEXT.md`, `.agents/memory/AI_HANDOFF.md`, and `.github/pull_request_template.md`).
3. Commit those files. Skills (`/review`, `/commit-cleanup`, `/create-pr`, `/handoff`, etc.) resolve any project overrides in `.agents/` first and fall back to the plugin's bundled standards and templates.

### 3. Refresh When the Plugin Updates

1. **Update the plugin on your machine:**
   - If installed via `agy plugin install`, re-run `agy plugin install https://github.com/rwdevlead/RWD.Ai.Stack` (or update via `/plugin` in `agy`).
   - If symlinked to your local clone, run `git pull` in `RWD.Ai.Stack`.
2. **Start a new `agy` session** so the updated plugin skills are loaded.
3. **Sync project-owned files (when standards/templates change):** Run `/project-ai-refresh` inside your project to align `AGENTS.md` and `.agents/memory/PROJECT_CONTEXT.md` with any updated standards.

### 4. Migrate an Existing Project (From Copied `.agents/` Bundle)

If an existing project already has `.agents/skills/`, `.agents/standards/`, and `.agents/templates/` copied from the original starter kit:
- Workspace `.agents/skills/` takes precedence over global plugins, so Antigravity would otherwise keep using the old copied skills.
- Run `/project-ai-refresh` in that project. It checks for project-specific customizations to preserve, removes unmodified redundant framework copies (`.agents/skills/`, `.agents/standards/`, `.agents/templates/`, `.agents/examples/`), and keeps your project-owned `AGENTS.md`, `.agents/memory/*`, and `.github/pull_request_template.md`.

---

## Quick Start: Using the Starter Kit in a New Project (Multi-Tool / Non-Plugin)

1. **Initialize or Copy the `starter/` directory** into your target software project:
   ```bash
   ./scripts/init-project.sh /path/to/your-new-project "YourProjectName"
   ```
   *(Or manually copy `cp -r /path/to/RWD.Ai.Stack/starter/. /path/to/your-new-project/`)*
2. **Run `/project-ai-setup` in your AI Assistant:** The setup skill inspects your repository, configures `AGENTS.md` and `.agents/memory/PROJECT_CONTEXT.md`, and automatically wires the IaC standards and skills only when `iac/`, Terraform, or Ansible files are detected.
3. **Refresh Existing Projects with `/project-ai-refresh`:** When `RWD.Ai.Stack` standards or skills evolve, copy the updated `starter/.agents/` assets and run `/project-ai-refresh` in your target project.

---

## Framework Maintenance Policy

The root `README.md` and `AGENTS.md` are living documents. Whenever framework features, directory layouts, skills, or standards are updated in this repository, `README.md` and `AGENTS.md` must be updated in the same change set.
