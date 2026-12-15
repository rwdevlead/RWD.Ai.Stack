---
name: security-scan
description: Run static analysis / SAST checks (CodeQL, Semgrep, Bandit, Checkov, etc.) and source-to-sink taint review on code changes or the repository. Trigger with "/security-scan" or "/sast".
argument-hint: "[optional path scope or tool name]"
---

# Purpose

Catch security vulnerabilities and CWE-class defects early using CodeQL, Semgrep, language security linters, and source-to-sink taint analysis.

---

## Step 1 — Discover Stack, Config, & Tools

1. **Inspect Scope & Stack:**
   - Determine target scope (argument path, changed files via `git diff --name-only`, or repository root).
   - Read `.agents/memory/PROJECT_CONTEXT.md` (if present) and `.agents/standards/coding-standards.md` (falling back to `../../standards/coding-standards.md` from this plugin).
2. **Check Existing SAST Configs & Installed CLIs:**
   - Look for existing configs: `.github/workflows/codeql*.yml`, `.semgrep*`, `sonar-project.properties`, `.bandit`, `.checkov.yml`, etc.
   - Check installed local scanners (`command -v`): `codeql`, `semgrep`, `bandit`, `gosec`, `trivy`, `checkov`, or language-native audit/lint tools.
3. **Discovery Gate (When No SAST Config Is Configured):**
   - If no SAST / CodeQL config exists in the repository, offer the user three options and follow their response:
     1. **Add now:** Scaffold a starter workflow/config (e.g., `.github/workflows/codeql.yml` tailored to the detected languages).
     2. **Add to TODO list:** Record a follow-up item in `TODO.md` (create `TODO.md` if needed).
     3. **Ignore:** Skip config scaffolding and proceed with the scan/audit.

---

## Step 2 — Execute Scan & Taint-Flow Analysis

1. **Run Installed Scanners:**
   - Execute any installed and configured local SAST/security tools against the target scope (e.g., `semgrep --config auto`, `codeql database create` + `analyze`, `bandit -r`, `gosec ./...`, `checkov -d .`).
   - If `gh` is installed and authenticated (`command -v gh` then `gh auth status`), optionally check remote CodeQL / code-scanning alerts for the repository.
2. **Manual Source-to-Sink Review (Always Run):**
   - Trace untrusted inputs (HTTP params, env/files, CLI args, external payloads) from **source** to **sink** (DB queries, shell execution, file paths, network requests, HTML/template rendering, deserializers).
   - Flag CWE-class patterns: SQL/command injection, path traversal, SSRF, XSS, unsafe deserialization, weak crypto/randomness, missing auth/authz checks, and hardcoded credentials.

---

## Step 3 — Report & Remediate

1. **Present Findings:**
   - Group by severity (**Critical / High / Medium / Low**).
   - For each finding, include: file path + line range, CWE/rule category, source-to-sink flow summary, and recommended fix.
   - If zero issues are found, state which tools/checks ran and what scope was reviewed.
2. **Apply Fixes (With Confirmation):**
   - Propose targeted, minimal fixes that satisfy static analysis without breaking behavior.
   - After user confirmation, apply edits and re-run the scanner and test suite to verify the finding is resolved.
