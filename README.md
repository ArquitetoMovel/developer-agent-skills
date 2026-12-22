# Developer Agent Skills

**English** · [Português (Brasil)](README.pt-BR.md)

Three reusable workflows for AI coding agents. Use them in a project to write
repository instructions, publish a GitHub pull request, or evaluate a Python
application that uses a language model.

| Skill | When to use it | What you get |
| --- | --- | --- |
| [`agents-md`](agents-md/SKILL.md) | An agent needs reliable setup, test, and Git instructions | A project-specific `AGENTS.md` or an audit of conflicting rules |
| [`git-pub`](git-pub/SKILL.md) | Local changes are ready for review | A commit, a pushed branch, and optionally a GitHub pull request |
| [`python-langfuse-eval`](python-langfuse-eval/SKILL.md) | You need to measure answer quality or compare two pipeline variants | Versioned test cases, evaluators, Langfuse experiments, and local reports |

Each directory contains a `SKILL.md` with an English description and workflow
instructions in Brazilian Portuguese. The agent follows those instructions in
your project. This repository contains Markdown files only, so there is no
application to build or evaluation runner to execute here.

## Quick start

From the root of the **project where you want to use the skills**, use the
[skills CLI](https://github.com/vercel-labs/skills#quick-start) with Node.js
and `npx` to preview the collection and install one skill.

```sh
npx skills add ArquitetoMovel/developer-agent-skills --list
npx skills add ArquitetoMovel/developer-agent-skills --skill agents-md
npx skills list
```

Replace `agents-md` with another name from the table, or omit `--skill agents-md`
to select from the collection interactively. Add `-g` for a user-wide install.

Open the target project in your agent and explicitly select the skill. For
example, in Codex, try this read-only first step in the chat.

```text
$agents-md Inspect this repository and list the setup and test commands you
can verify. Show me any conflicting instructions before editing files.
```

The prompts below use Codex's `$skill-name` syntax. In clients with slash
commands, use the corresponding command, such as `/agents-md`.

### Manual installation for Codex

If you already have a checkout, copy the **entire skill directory** so the agent
can open its templates and examples. For example, run these commands from the
root of the target project, adjusting the checkout path as needed.

```sh
source_dir="$HOME/Developer/developer-agent-skills"
mkdir -p .agents/skills
cp -R "$source_dir/python-langfuse-eval" .agents/skills/
```

Use `$HOME/.agents/skills/` as the destination to share a skill across projects.
Manual copies stay at the version you copied. Review local edits before copying
an update. If the skill is missing from the selector, check that the path ends
in `.agents/skills/<skill-name>/SKILL.md` and restart Codex. See
[Codex skill discovery](https://developers.openai.com/codex/skills/#where-codex-loads-local-skills)
for supported locations.

## Workflows

### Create or audit an AGENTS.md

Invoke `agents-md` explicitly when you want to give future agents a short guide
to working in the repository. It checks manifests, scripts, CI configuration,
and existing documentation for evidence of how the project works.

```text
$agents-md Refactor our root AGENTS.md. Check the commands against CI, flag
conflicts with CLAUDE.md, and move long explanations into linked guides.
```

For a new file, the agent adapts the [AGENTS.md template](agents-md/references/AGENTS.md)
to cover setup, build and test commands, key directories, coding conventions,
Git rules, and known pitfalls. If tests are missing, it records that gap.
For an existing file, it checks for duplicate or contradictory instructions
and asks you to resolve conflicts before overwriting anything. In a monorepo,
it also considers local instructions for directories with different stacks.

### Publish a GitHub pull request

Use `git-pub` from a Git checkout. For repository and pull request creation,
you need the GitHub CLI (`gh`), an authenticated account (`gh auth login`),
and permission to publish to the destination.

```text
$git-pub Publish only the changes in src/parser.py and tests/test_parser.py
from the current branch to origin. Show me the commit message before pushing
and the PR title and body before opening the PR against main.
```

The workflow stages changes, creates a commit, offers a message review before
the push, and can open a PR using `gh pr create`. If the project has no GitHub
repository yet, the skill can check for a matching name, create the repository,
configure `origin`, and push the first branch. Specify the owner and visibility
when requesting a new repository.

**For a preview only**, ask for a proposed file list and draft messages, and
explicitly tell the agent to stop before staging, committing, or publishing.

### Evaluate a Python application with Langfuse

Use `python-langfuse-eval` in a Python project with a callable model, agent,
or pipeline. A useful first task is to define the cases locally before paying
for model calls or sending data to another service.

```text
$python-langfuse-eval Inspect our support assistant and build a small JSONL
dataset from docs/. Include questions it should answer, refuse, or clarify.
Run offline validation and stop before calling a model or writing to Langfuse.
```

The skill guides the agent through seven stages in the target project.

1. Identify the target's inputs, outputs, baseline variant, and fields allowed in reports and telemetry.
2. Create or extend a versioned JSONL dataset and validate it offline with Pydantic and pytest.
3. Sync approved cases to a versioned Langfuse dataset using stable IDs to avoid duplicates.
4. Check objective criteria in Python and use a versioned judge rubric for semantic criteria.
5. Calibrate the judge with a good answer and examples that each isolate a specific error.
6. Review a three-case smoke test before running the full experiment and recording aggregate metrics.
7. Save timestamped JSON reports and compare quality, latency, token usage, and estimated cost.

For remote runs, configure `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, and
`LANGFUSE_HOST` in the target environment, plus any credentials your model
provider requires. Keep secrets out of Git. The workflow calls for approval
before spending tokens or writing to Langfuse. Agree on which fields can leave
the project and keep raw retrieved passages and personal data out of telemetry.

The [Python reference](python-langfuse-eval/reference.md) provides implementation
patterns. The [worked examples](python-langfuse-eval/examples.md) show JSONL
cases, calibration probes, a rubric, and a sample comparison. Adapt the field
names before combining them. For instance, the examples use `question` where
the reference schema uses `input_text`.

Options such as `--validate-only`, `--calibrate`, `--limit 3`, and
`--compare baseline candidate` belong to scripts the agent builds in your
project. Comparisons require the same dataset, matching applicable case
counts per metric, and the same judge rubric version when a judge is used.

## Adding or updating a skill

1. Put each workflow in its own top-level directory with a `SKILL.md` file.
2. Use YAML front matter with a `name` matching the directory and a `description` that explains when to use it.
3. Keep templates and extended examples in the skill directory. Link to them with relative paths so they travel with the skill.
4. From this repository's root, run `npx skills add . --list` to check discovery. Then try the skill in a disposable project and verify its output and approval steps.

The repository has no automated test suite. Discovery checks that the CLI
can find the skill. A trial run checks what the agent actually does.
