# Codex Setup

This fork runs the AI Job Search framework in Codex. The original `.claude/`
directory remains unchanged for upstream compatibility; Codex uses `AGENTS.md`
and the repository skills under `.agents/skills/`.

## Prerequisites

- Codex app, CLI, or IDE extension
- Python 3.10+
- Bun
- A LaTeX distribution providing `lualatex` and `xelatex`
- Optional: `pdftotext` from Poppler for ATS text-layer checks

The portal CLI dependencies are installed with:

```bash
for tool in jobbank-search jobdanmark-search jobindex-search jobnet-search linkedin-search freehire-search; do
  (cd ".agents/skills/$tool/cli" && bun install)
done
```

## Open in Codex

Open this repository as the workspace. Codex automatically discovers:

- `AGENTS.md` for persistent candidate and workflow instructions
- `.agents/skills/*/SKILL.md` for reusable job-search workflows

No Claude Code installation, Anthropic account, or Anthropic API key is needed.

## First run

Start with the setup skill in a Codex task:

```text
$setup
```

You can also say, “Set up my job-search profile.” The setup workflow offers
three inputs: files under `documents/`, one CV/resume, or a guided interview.

The main workflows are:

- `$scrape` — find and deduplicate matching jobs
- `$rank` — score new jobs and produce a shortlist
- `$apply <URL or posting text>` — evaluate fit and draft reviewed documents
- `$outcome <company>` — record application progress or results
- `$interview <company>` — create stage-specific interview preparation
- `$expand` — enrich the profile from documents and verified public sources
- `$upskill` — turn recurring job gaps into a learning plan
- `$add-template`, `$add-portal`, `$reset` — maintain the workspace

Codex skills can also trigger from equivalent natural-language requests; the
`$name` form is useful when you want to select a workflow explicitly.

## Verification

Validate the repository after dependency or workflow changes:

```bash
python3 -m unittest discover -s tests -t . -v
python3 tools/security_guards.py
python3 tools/lint_skills.py

for tool in jobbank-search jobdanmark-search jobindex-search jobnet-search linkedin-search freehire-search; do
  (cd ".agents/skills/$tool/cli" && bun run typecheck)
done
```

The document workflow additionally requires the LaTeX smoke tests documented in
`SETUP.md`. Those compiler requirements are the same for Codex and Claude Code.
