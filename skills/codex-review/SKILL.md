---
name: codex-review
description: >
  Get a second-opinion code review from OpenAI Codex CLI (a different model
  family) after completing a task. Use this when the user asks to "review with
  codex", "have codex check this", "get a second opinion", "review everything we
  just did", or wants an independent bug/quality pass on recent changes. Codex
  runs read-only and only reports findings — it never edits files.
---

# Codex Second-Opinion Review

This skill delegates a code review to the locally-installed **Codex CLI**
(`codex`, an OpenAI model — different family from Claude). The point is an
*independent* review: Codex did not write this code and is not anchored on
Claude's reasoning, so it surfaces a different class of issues.

**Codex reviews. It does not fix.** Always run read-only. Claude collects
Codex's findings, evaluates them, and presents the analysis to the user. The user
decides what to act on.

## When to use

- After completing a task, when the user wants a bug/quality check.
- Triggers: "review with codex", "get a second opinion", "have codex look at
  this", "review everything we just did", "check for bugs/improvements".

## Preflight

1. Confirm Codex is installed: `codex --version`. If missing, tell the user and stop.
2. Determine the scope of what to review:
   - If reviewing changes Claude just made and the directory **is a git repo**,
     prefer the native `codex exec review` (see below) — it understands diffs.
   - If **not a git repo**, or reviewing specific files, use `codex exec` with an
     explicit prompt and file list.
3. Always use `--sandbox read-only` (or the `review` subcommand, which is
   read-only by design). Never use `workspace-write` or bypass flags for a review.

## How to run

### Case A — git repo, reviewing recent changes (preferred)

Use Codex's purpose-built review command. Pick the flag matching the scope:

```bash
# Uncommitted work (staged + unstaged + untracked) — most common after a task
codex exec review --uncommitted

# Against a base branch (e.g. a feature branch vs main)
codex exec review --base main

# A specific commit
codex exec review --commit <sha>
```

Add focused instructions as a prompt argument when the user has a concern:

```bash
codex exec review --uncommitted "Focus on auth logic, error handling, and edge cases."
```

### Case B — not a git repo, or specific files

Run a read-only exec with an explicit review prompt. Pipe the prompt via stdin to
avoid shell-quoting issues on Windows/PowerShell:

```bash
codex exec --sandbox read-only - <<'PROMPT'
You are doing an independent code review. Review the following files for bugs,
correctness issues, security problems, edge cases, and concrete improvements.
Do not rewrite the code — list findings with file:line, severity
(critical/high/medium/low), and a one-line suggested fix.

Files to review:
- path/to/file1
- path/to/file2
PROMPT
```

### Notes

- Default model comes from `~/.codex/config.toml` (currently `gpt-5.5`). Override
  per-run with `-m <model>` only if the user asks.
- Codex review runs can take a minute on larger diffs. If it's a big change,
  consider running it in the background and reporting when done.
- On Windows, prefer the Bash tool with heredocs for multi-line prompts; PowerShell
  quoting of review instructions is error-prone.

## After Codex responds

Do **not** just paste Codex's raw output. Claude must:

1. **Triage each finding** — confirm whether it's real by checking the actual
   code. Codex can be wrong or flag non-issues; an independent reviewer that's
   never corrected is just noise.
2. **Present a consolidated analysis** grouped by severity:
   - ✅ Confirmed issues worth fixing (with file:line and why)
   - 🤔 Worth considering / stylistic / debatable
   - ❌ Flagged but not actually a problem (and why Codex was wrong)
3. **Recommend** what to fix, and ask before making changes — the review itself
   never edits anything.

## Guardrails

- Read-only always. A review must not modify the working tree.
- Never use `--dangerously-bypass-approvals-and-sandbox` for reviews.
- Treat Codex output as input to Claude's judgment, not as ground truth.
