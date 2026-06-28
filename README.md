# Claude Code → Codex Review Skill

A [Claude Code](https://code.claude.com) **skill** that delegates a second-opinion
code review to the [OpenAI Codex CLI](https://github.com/openai/codex). After you
finish a task, Claude hands the recent changes to Codex (a *different* model
family) for an independent bug and quality pass — then **vets Codex's findings**
before showing you the results.

## Why this one is different

Most Claude↔Codex bridges just pipe Codex's raw output back to you. This skill
adds a **triage step**: Claude verifies each finding against the actual code and
sorts them into ✅ confirmed / 🤔 debatable / ❌ false alarm. An un-reviewed
reviewer is just noise — a second model is only useful if a first model checks it.

Codex runs **read-only**. It reviews and reports; it never edits your files.

## Requirements

- [Claude Code](https://code.claude.com)
- [Codex CLI](https://github.com/openai/codex) installed and authenticated
  (`codex --version`). Version with the `codex exec review` subcommand
  (~0.14+) recommended; the skill falls back to a plain review prompt otherwise.

## Install

Copy the skill into your Claude Code skills directory:

```bash
# user-level (all projects)
cp -r skills/codex-review ~/.claude/skills/

# or project-level
cp -r skills/codex-review .claude/skills/
```

## Usage

Just ask Claude, after completing a task:

- "review with codex"
- "get a second opinion on what we just did"
- "have codex check this for bugs"

Claude will run `codex exec review --uncommitted` (in a git repo) or a read-only
review prompt (otherwise), then present a triaged, severity-grouped analysis and
ask before changing anything.

## License

MIT — see [LICENSE](LICENSE).
