# evalkit

Evaluate prompts and Agent Skills: statically against Anthropic's published
guidance, and behaviourally by running them through the Claude CLI and
comparing variants on the same cases.

Standard library only, Python 3.11+. See [docs/design.md](docs/design.md).

## Capabilities

- `prompt-lint`: Static checks of prompts and Agent Skills against published guidance
- `behaviour-eval`: Runs prompt variants through the Claude CLI and compares them on the same cases
- `regression-gate`: Fails CI when a prompt or skill gets worse

## Status

All four phases: `lint`, `init`, `run`, `score`, `compare`, the model judge,
`calibrate`, `ablate` and `gate`.

## Use

```
python3 -m evalkit lint path/to/skill_pack            # every SKILL.md below it
python3 -m evalkit lint my.prompt.toml my.skill.toml  # subject files
python3 -m evalkit lint skills/ --min-severity warn --format json
python3 -m evalkit init path/to/skill                 # writes evals/suite.toml

python3 -m evalkit run     suite.toml [--jobs 4]      # runs only what isn't stored yet; 4 at a time by default
python3 -m evalkit score   suite.toml [--verbose]     # pass and trigger rates; no model calls
python3 -m evalkit score   suite.toml --keys reports/x/keys.txt   # also archive the keys behind it
python3 -m evalkit compare suite.toml control skill   # paired lift with a 95% interval
python3 -m evalkit calibrate suite.toml labels.jsonl  # judge vs your labels
python3 -m evalkit ablate  suite.toml skill           # what each section and file is worth
python3 -m evalkit gate    suite.toml skill@main skill --max-drop 0.1   # CI regression check
```

`lint` exits 1 when any finding is an error.

## Suites

```toml
samples       = 3             # runs per variant per case
allowed_tools = ["Bash"]      # pre-approved for every variant; edits are always allowed
timeout       = 600           # seconds per run

[variant.control]             # no subject: the same run without the skill
[variant.skill]
subject = ".."                # a skill directory, *.skill.toml or *.prompt.toml
model   = "claude-sonnet-5-5" # optional; overrides the subject's own

[[case]]
id     = "char-counter"
input  = "Build a live character counter in Datastar Pro..."
files  = { "index.html" = "file:fixtures/empty.html" }   # copied in before the run
checks = [{ regex = "data-bind" }, { contains = "280", in = "index.html" }]
```

Checks: `contains`, `regex` (both on the final text, or a file with `in`),
`file_exists`, `tool_called`, `judge`, and `all` / `any` over a list of checks.
A run passes when all of its case's checks pass; `score --by-check` gives each
check's own pass rate, for cases where each check is one thing to find.

### Cases on a repository

A case can start from a commit of a local clone instead of an empty project,
for example to review a pull request at the head the reviewer saw:

```toml
settings = "file:review.settings.json"   # Claude Code settings for every run

[[case]]
id       = "pr-48"
input    = "Review PR 48 against base 5d76260e at head 4771160b."
checkout = { from = "${TARGET}", head = "<40-char sha>", base = "<40-char sha>", ref = "refs/pull/48/head" }
checks   = [{ judge = "K1: names the tuple-slot alias" }]
```

The checkout is a new repository fetched by SHA from the clone: the head and its
history, the base, nothing later, and an `origin` that is itself, holding `ref`.
The trace keeps only the files the run added or changed, not the checkout.

`settings` is written to the run's `.claude/settings.json`, so a suite can turn
on Claude Code's sandbox, deny reads of paths that would give the answer away,
and close the network. `${NAME}` in `from` and in `settings` is read from the
environment at run time, and an unset one fails the run, since an empty path in
a deny rule would deny nothing. Neither the clone's path nor the variables are
part of the key; the commits and the settings text are.

`allowed_tools` applies to prompt variants too, so a prompt with `tools =
["Bash"]` can run Bash without asking.

## The judge

`{ judge = "The page shows the count in red past 280 characters" }` asks a
model whether one run meets one criterion. It sees the criterion, the final
reply and the files the run left, and answers pass or fail with a reason.

```toml
[judge]
model  = "claude-sonnet-5-5"   # the default; pick one that isn't the model under test
effort = "low"
```

`run` judges each run as soon as it finishes, in the same worker, so judge calls overlap the runs still going; it then judges any stored run that still has no verdict, through the same
isolated CLI and login as the runs themselves. Verdicts are cached under a hash
of the criterion, the judge model and effort, and the exact trace, so `score`
and `compare` never call the model, and a re-run trace is judged afresh. A run
still waiting for a verdict is left out of `score` and counted.

Judges are wrong sometimes, so check yours: `evalkit calibrate suite.toml
labels.jsonl` writes every verdict to `labels.jsonl` with `"label": null`. Set
each label to `true` or `false` (or delete the line), run it again, and it
reports how often the judge agrees with you, whether it errs lenient or strict,
and each disagreement with the judge's reason.

For skill variants `score` also reports the **trigger rate**, the share of runs
where Claude actually loaded the skill, and `compare` reports lift on those runs
alone. A skill that never triggers and one that triggers but doesn't help need
different fixes.

## Ablation

`evalkit ablate suite.toml skill` runs the variant once more per piece, each
time with one piece left out, and ranks the pieces by how much the pass rate
drops without them. A skill's pieces are the `##` sections of its `SKILL.md`
body (code fences are skipped) and each file beside it; a prompt's are its
sections, its examples as one piece, and each document. A piece whose removal
changes nothing is a candidate for cutting. Ablated skills are written to
`.evalkit/ablate/` and keyed by content like any other run, so re-running costs
nothing until the skill changes.

## Gate

`evalkit gate suite.toml BASE HEAD --max-drop 0.1` runs whatever is missing,
compares HEAD with BASE, and exits 1 only when the whole 95% interval of the
lift lies below `-0.1`, meaning HEAD is likely worse by more than 10 points. It
also exits 1 when runs fail, since the result would be incomplete. Either side
can be `variant@<git rev>`: the suite is checked out at that revision in a
temporary `git worktree` and the variant is taken from there, while the cases
always come from the current suite. So `gate suite.toml skill@main skill`
checks a branch's edit to a skill against main. With few cases the interval is
wide and a real drop can pass; `gate` warns when the interval is wider than
twice the allowed drop.

## How runs work

Each run is `claude -p` in a fresh temporary project with its own
`CLAUDE_CONFIG_DIR`, so none of your installed skills, CLAUDE.md, plugins,
settings or MCP servers leak in. A skill under test is copied into the project's
`.claude/skills/`; a prompt replaces Claude Code's system prompt. Every run
checks the loaded-skills list and fails if the control saw the skill under test,
or the skill variant didn't load it.

Each run's scratch is its own. Its temp root holds its project, config and a
`tmp/` that `TMPDIR`, `TMP`, `TEMP` and `CLAUDE_CODE_TMPDIR` all point to, so the
sandbox gives Bash a per-run `$TMPDIR` too, and `CARGO_TARGET_DIR` is in that
`tmp/`, so no run builds against another's stale target dir. Each run also gets
`--settings` that deny sandboxed commands the host's temp dir and `/tmp` and
re-open only the run's own root. Command-line settings merge over the suite's, so
a suite can't lift the deny.

That deny binds sandboxed Bash only. Claude's Read, Grep and Glob tools can still
read a sibling run's root, and Bash can run unsandboxed if the suite allows it.
For a run that must be blind to other runs, set `isolated = true`:

```toml
isolated = true
readable = ["~/.cargo", "~/.rustup"]   # re-opened to sandboxed Bash; optional
```

The file tools then refuse reads outside the run's working directory
(`permissions.blockReadsOutsideWorkingDirectories`), and Bash runs in the
sandbox or not at all (`failIfUnavailable`, no unsandboxed commands). The block
also hides your home directory and the other user-file roots from sandboxed
Bash, so list in `readable` what its tools need, such as cargo's caches. Both
keys are part of each run's key, and the keys manifest says whether a suite was
isolated.

Two limits remain. Concurrent suites only cover each other when they share a
temp dir: a run started with another `TMPDIR` lives outside this run's deny. And
keep `TMPDIR` short, because Claude Code falls back to a temp dir under the
system default when the path is long, and that dir is denied.

Each record carries the isolation policy it ran under (`plan.ISOLATION_POLICY`).
Records made before private scratch load as policy 0; `run` re-runs them rather
than reuse them, and `score` counts any it still sees.

The CLI ends each turn with a result event. A message can arrive after the
answer, such as a background-task notice, and the run then replies in a turn of
its own. That reply is not the answer: the trace keeps the first result's text,
adds tokens and time over every turn, and records `turns`. A message that arrives
while the first turn is still working stays in it. `score` counts runs with more
than one turn, and the keys manifest lists each run's turns.

Runs use your Claude subscription login, never the API: `ANTHROPIC_API_KEY` is
removed from each run's environment. The login comes from
`CLAUDE_CODE_OAUTH_TOKEN` if set (create one with `claude setup-token`; needed
on macOS, where the login lives in the keychain), otherwise from a copy of
`~/.claude/.credentials.json`.

Traces go to `.evalkit/<suite>.jsonl` beside the suite (add `.evalkit/` to
`.gitignore`). Each is keyed by a hash of everything that can change the result:
the skill's files or the rendered prompt, model, effort, allowed tools, the
case's input and fixtures, and the sample number. Change a skill and only its
runs repeat; change a check and `score` re-judges without calling the model. A
new Claude CLI version re-runs everything. Failed runs aren't stored, so the
next `run` retries them.

`score --keys FILE` writes the manifest behind a score: one row per run of the
current suite with its content key, variant, case, sample, the stored run's CLI
version, trace hash, turns and isolation policy, and its result (`pass`, `fail`,
`unjudged` or `missing`). The header names the suite file by hash and says
whether it was `isolated`. Anyone with the suite can recompute the
keys, and anyone with the store can find each run and check its hash, without
calling a model. It holds no prompt, input or output, so it can be archived beside
a report. It never replaces an existing file. It identifies the runs behind a
score; it does not by itself prove they were isolated.

Each finding names the rule, the
file, and the Anthropic page the rule comes from.

## Subjects

A **skill** is a directory with a `SKILL.md`; that file stays canonical. A
`*.skill.toml` points at one and says where it must work:

```toml
schema  = 1
kind    = "skill"
from    = "../skill_pack/web_dev/datastar-pro"
targets = ["claude-code"]        # claude-code | claude.ai | api
```

A **prompt** is a `*.prompt.toml` holding only what the `claude` CLI can apply:
model, effort, tools, ordered sections rendered as XML tags, examples, and the
user turn. Messages API fields the CLI can't set (`max_tokens`, `temperature`,
`thinking`, ...) are rejected with the reason.

```toml
schema = 1
kind   = "prompt"
id     = "reviewer"
model  = "claude-opus-5-5"
effort = "high"

[[section]]
name = "instructions"
text = "file:reviewer/instructions.md"   # relative to this file, inside the repo
# "body:agents/reviewer.md" reads a Markdown file without its YAML frontmatter,
# such as a Claude Code subagent definition.

[[example]]
input  = "..."
output = "..."

[user]
template = "Review this change: {{input}}"
```

## Lint rules

| Rule | Checks |
|---|---|
| `skill.name` | 1–64 of `[a-z0-9-]`, matches its directory, no reserved words |
| `skill.description.limits` / `.style` | ≤1024 characters, no XML; third person, says when to use it |
| `skill.listing` | description + `when_to_use` ≤ 1,536 characters |
| `skill.portable` | Claude Code-only keys (error when `targets` excludes Claude Code); unknown keys |
| `skill.compatibility` / `skill.metadata` | ≤500 characters; metadata values are strings |
| `skill.body` | < 500 lines, < ~5k tokens (estimated) |
| `skill.refs` / `skill.paths` | links resolve, one level deep, table of contents past 100 lines; forward slashes |
| `skill.cases` | an eval suite with at least 3 cases |
| `prompt.examples` | 3–5 examples |
| `prompt.tone` | capitalised MUST/NEVER emphasis; rules stated only as negatives |

The limits live in `evalkit/rules.py` with the page each comes from and the
date it was last checked.

## Develop

```
python3 -m unittest discover -s tests -t .
python3 -m mypy        # strict; CI-only dependency
```
