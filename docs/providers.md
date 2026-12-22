# Workers on other providers

By default every worker is a Claude Code session. Orca can also start a supervised worker on another agent, such as
Antigravity or OpenCode v2, under the same Run, with the same `worker_done` and `ask`. This page says
when the team uses one, how each agent is set up, and how a new provider is accepted.

Everything here is checked on Orca 1.4.245, Antigravity `agy` 1.4.2 and OpenCode 2.2.2. A point that is not is
marked `(unverified)`. Points that name a later Orca version come from that version's `--help` and release notes;
the smoke test has not been run again on Orca 1.4.258. Three points were observed on Orca 1.4.258 with OpenCode
2.3.0: the escalation of an `ask` rule, a follow-up `send` to a finished worker, and the OpenCode model at launch.
The Antigravity setup below was observed again on Orca 1.4.280 with `agy` 1.5.18: an Antigravity worker on `agy`
with its Engram tools. The model ids `gemini-helium-*` and `gemini-4-neon-*` come from `agy models` (`agy` 1.6.2, a
Google AI Pro account) and `opencode-go/minimax-m4` from `opencode models` (OpenCode 2.6.7), both read on
2026-12-22; no worker has run on Helium or MiniMax M4 here, so each passes its smoke test first.
The gotchas behind each step are in [gotchas](./gotchas.md#other-providers).

## When the team uses them

The stack lists its other providers in the optional `providers:` section of the stack's config file
(`STACK_CONFIG_FILE` in the env file), documented in [`config/stack.example.yaml`](../config/stack.example.yaml).
The chat that writes the env file turns it into the `PROVIDER_*` keys
([Writing the env file](../tools/README.md#writing-the-env-file)). With no `providers:` section, or an empty one,
every worker is Claude, with the model of its seniority.

Each entry names the Orca agent id, the model id passed at launch (empty when Orca cannot pass one) and the task
kinds it takes. Several entries may name the same agent when their models differ, such as two Antigravity models;
no two entries name both the same agent and the same model.

| Task kind | What it is |
| --- | --- |
| `explore` | Read-only exploration and mapping |
| `docs-draft` | A documentation draft that the Tech-lead or a Claude writer finalizes |
| `mechanical` | A small change that follows a pattern: a rename, a lint or format fix, a test that copies an existing one |
| `ui-fix` | A fix of a UI bug reported with a screenshot, if not high risk |
| `senior` | A unit the [seniority table](../agents/README.md#seniority) gives to `models.senior`, if not high risk, and only when needed (below). `senior` covers developer units only: review, QA and other judgment work stay with Claude |

There is no `mid` kind: a unit the seniority table gives to `models.mid` stays with `models.mid`, unless it fits a
kind above, such as `ui-fix`.

The example in `config/stack.example.yaml` is an illustration, in this order: Gemini Helium on Antigravity for
`explore`, `docs-draft` and `mechanical`; Gemini Neon on Antigravity for `senior`; OpenCode v2 as the fallback for
`mechanical`; MiniMax M4 on OpenCode for `ui-fix`; Claude for everything else. Each stack sets its own. These rules
are fixed, whatever `providers:` says:

- **Order is preference.** When several entries take a kind, the first in config order is the primary. The next
  one takes the unit when the primary is out of quota or fails to launch. With none left, the unit goes to Claude,
  with the model of its seniority. The env file keeps that order in `PROVIDER_<i>_*`
  ([Writing the env file](../tools/README.md#writing-the-env-file)).
- **`senior` only when needed.** A `senior` unit goes to a provider only when Claude's quota is short, or the unit
  is a bug fix in an existing repository; otherwise it goes to `models.senior`. Neon, the example's `senior`
  entry, is for every stack on those terms: its quota use is heavy, about 10.9M tokens per SWE-rebench problem.
- Claude takes every kind, every unit no provider lists, and all review, QA and other judgment work.
- A unit with a high-risk item goes to Claude, unless the stack's `conventions:` let a `senior` provider take it;
  that unit then gets an independent reviewer ([review and QA](../agents/README.md#review-and-qa)).
- Claude reviews the output of every `explore`, `docs-draft`, `mechanical` and `ui-fix` unit before it counts. The
  output of a `senior` unit gets the verification a Claude senior unit gets, not that blanket review.
- A provider is used only after [its smoke test](#accepting-a-new-provider-the-smoke-test) passes.

A brief for an `explore`, `docs-draft`, `mechanical` or `ui-fix` unit lists the exact files and commands it may
use, forbids everything else, and says whether it may commit ([brief template](../agents/templates/brief.md)). A
`ui-fix` brief also names the screenshot's path, stored outside every repository, and the expected behaviour. A
`senior` unit gets the full brief a Claude senior worker gets, with no exact-files list beyond the project's rules.
The routing is the Tech-lead's ([Tech-lead card](../agents/roles/tech-lead/SKILL.md)).

## Antigravity

Orca agent id `antigravity`. Orca runs its own Antigravity chat runtime for it, separate from the `agy` CLI you
may use yourself.

### Antigravity setup

1. **HUMAN:** in Orca, sign in to Antigravity with a Google account, before the first Antigravity chat. Since Orca
   1.4.278 every Antigravity chat runs the `agy` CLI (`agy acp`), and Orca's Sign in signs `agy` itself in; with a
   Google account `agy` keeps its own home, `~/.gemini` ([gotchas](./gotchas.md#antigravity-chats-run-on-agy)).
2. **HUMAN:** check Orca's permission setting for Antigravity. Its default is full access: nothing stops a write
   or a command, and on Orca 1.4.280 Orca's default args for Antigravity hold `--dangerously-skip-permissions`. The
   brief is then the only limit: for an `explore`, `docs-draft`, `mechanical` or `ui-fix` unit it lists the exact
   files and commands allowed; a `senior` entry gets the full brief a Claude senior worker gets, so only that brief
   and the project's rules limit it ([gotchas](./gotchas.md#antigravity-has-full-access-by-default)).
3. Give `agy` the Engram MCP server, with the absolute path of `engram`:

   ```bash
   agy mcp add engram "$(command -v engram)" mcp --tools=agent
   agy mcp list
   ```

   Expected: `agy mcp list` names `engram`. `agy mcp add` writes `~/.gemini/config/mcp_config.json`, the file an
   Antigravity worker reads on Orca 1.4.280. A running Antigravity session loads it only after a restart.

   Alternative, not tried here: since Orca 1.4.288, when Engram is one of Orca's own MCP servers (Settings →
   Agents → Skills & MCP → "MCP servers") and the human lets Orca edit Antigravity's MCP file, Orca keeps its
   servers in that same file and leaves the other entries in place
   ([gotchas](./gotchas.md#antigravity-reads-mcp-servers-from-agys-home)). The `agy mcp add` lines above are the
   checked path; whether `agy mcp list` names the entries Orca writes is `(unverified)`.

### Start an Antigravity worker

The model id carries the effort as a suffix, such as `gemini-helium-low`, `gemini-helium-medium`,
`gemini-helium-high` or `gemini-helium-xhigh`. There is no plain id, and no `--effort`. `agy models` lists the ids
of the signed-in account; on Google AI Pro, with `agy` 1.6.2, they are Gemini Helium, Neon, Carbon and Hydrogen.

```bash
orca orchestration worker-start \
  --spec "Your brief is the file <absolute brief path>. Read it whole first and follow it exactly." \
  --task-title "<title>" --worktree new-child --name <worktree name> --repo path:<repo path> --base-branch <ref> \
  --agent antigravity --model gemini-helium-medium --json
```

With two `antigravity` entries, pass the model of the entry the unit goes to, such as `gemini-4-neon-high` for a
`senior` unit ([Tech-lead, Providers](../agents/roles/tech-lead/SKILL.md#providers)).

- **Helium only through agy.** Start Helium with `--agent antigravity --model gemini-helium-medium`, never through
  another provider: OpenCode also lists Helium models, such as `google/gemini-helium`, that run on another
  provider's account ([gotchas](./gotchas.md#opencode-also-lists-gemini-helium)).
- **Neon only when needed.** Start Neon with `--model gemini-4-neon-high` only for a `senior` unit that needs it
  ([when the team uses them](#when-the-team-uses-them)).

### Antigravity limits

- Under a loose brief the model reads unrelated files and runs exploratory commands, such as `env`, `ps` and
  `find`. With the default full access nothing stops them, and `env` prints every variable of its environment to
  the model provider ([gotchas](./gotchas.md#every-worker-inherits-orcas-environment)).
- Only the effort levels above exist; there is no plain model id.

## OpenCode v2

Orca agent id `opencode2`. OpenCode reads its own config (`~/.config/opencode/opencode.json` by default `(unverified)`),
and Orca passes neither a model nor an effort to it. The agent id `opencode` takes a model at launch on an existing
worktree ([start line](#start-an-opencode-worker)).

### OpenCode setup

1. **A primary worker agent as the default.** OpenCode starts on `default_agent` only when that agent has
   `mode: primary` and is not hidden; otherwise it falls back to `build` without a word. Define one primary agent,
   `team-worker`, with a worker prompt and its permissions, and make it the default. This also changes your own
   default agent when you run OpenCode by hand. Scoping it to Orca's sessions through Orca's per-agent
   environment, `OPENCODE_CONFIG_CONTENT`, is `(unverified)`.

   The shape below is `(unverified)` beyond `mode: primary`, `default_agent`, `{file:<path>}` and the rule order.

   ```json
   {
     "$schema": "https://opencode.ai/config.json",
     "default_agent": "team-worker",
     "agent": {
       "team-worker": {
         "mode": "primary",
         "description": "Supervised Orca worker",
         "model": "<provider>/<model>",
         "prompt": "{file:./prompts/team-worker.md}",
         "permission": {
           "edit": "allow",
           "bash": {
             "*": "allow",
             "git push *": "allow",
             "git push --force*": "ask",
             "git push * --force*": "ask",
             "git push -f*": "ask",
             "git push * -f*": "ask",
             "git push *+*": "ask",
             "git rebase *": "ask",
             "git reset --hard *": "ask"
           }
         }
       }
     },
     "mcp": {
       "engram": { "type": "local", "command": ["<absolute path to engram>", "mcp", "--tools=agent"], "enabled": true }
     }
   }
   ```

   The rule for `"*"` is the stack's choice; a rule set to `ask` parks the worker on a prompt, which Orca escalates
   to the Tech-lead with an `approval` ([Tech-lead, Run](../agents/roles/tech-lead/SKILL.md#run)). Observed on Orca
   1.4.258 with OpenCode 2.3.0: `git push --force origin main` under an `ask` rule raised the escalation "Worker is
   waiting for permission"; after `orca orchestration deny`, the worker carried on and reported the rejection, "The
   user declined this tool call".

2. **The permission order.** The last matching rule wins, in config order. So the `ask` rules for a force push
   come after `"git push *": "allow"`, and `git rebase *` and `git reset --hard *` stay `ask`. These patterns do
   not cover combined short flags such as `-uf`, `git -C <dir> push --force` or `git -c ... push`.
3. **The worker prompt**, `~/.config/opencode/prompts/team-worker.md` `(unverified)`, at least:

   ```text
   You are a supervised worker started by Orca. Your brief is the file the task names: read it whole first and
   follow it exactly. Use only the files and commands it allows. Do not run git add, git commit or git push
   unless the brief allows it. Ask questions with orca orchestration ask. End with exactly one worker_done.
   ```

4. **HUMAN: pick the model once.** The TUI starts on the most recent model, from OpenCode's state file
   `model.json` (its `recent` list), not on the agent's `model`. Open OpenCode and pick the intended model once, or
   start the worker with `--agent opencode --model <model id>` ([start line](#start-an-opencode-worker)).
5. **Check the config.** `opencode debug config` shows the resolved config; trust it over `opencode mcp list`,
   which may show no servers when the config has them. After an edit, run `opencode reload`.

### Start an OpenCode worker

Orca refuses `--model` for `opencode2` ("does not support launch-time model selection"), and `--effort` is not
supported. So the worktree is created first, then the worker starts on it:

```bash
orca worktree create --repo path:<repo path> --name <worktree name> --base-branch <ref> --setup skip --json
orca orchestration worker-start \
  --spec "Your brief is the file <absolute brief path>. Read it whole first and follow it exactly." \
  --task-title "<title>" --worktree path:<worktree path> --agent opencode2 --json
```

Read `<worktree path>` from the `--json` output of `worktree create`. Run it from the Tech-lead's chat, so the
worktree nests under the Tech-lead's: Orca records it as a child of the caller when it can infer one from the Orca
terminal or current directory (`orca worktree create --help`).

To set the model at launch instead, start the worker on the same existing worktree with the agent id `opencode`:
"OpenCode model selection requires an existing worktree, a verified execution-host CLI, and an available model;
effort is unsupported" (`orca orchestration worker-start --help`).

```bash
orca orchestration worker-start \
  --spec "Your brief is the file <absolute brief path>. Read it whole first and follow it exactly." \
  --task-title "<title>" --worktree path:<worktree path> --agent opencode --model <model id> --json
```

On Orca 1.4.258 this ran `opencode acp` on that model, for the session and every message, and left OpenCode's saved
model list unchanged. It was observed with OpenCode 2.3.0, on which `opencode` and `opencode2` ran the same binary;
the rest of this page was checked on 2.2.2. A `mechanical` entry stays on `opencode2` with the start line above.

**MiniMax M4 for `ui-fix`.** The example's `ui-fix` entry starts this way, on an existing worktree, with
`--agent opencode --model opencode-go/minimax-m4`: MiniMax M4 on the OpenCode Go plan. Its brief names the
screenshot's path, stored outside every repository, and the expected behaviour; Claude reviews its output, as for
every non-Claude `ui-fix` unit. models.dev lists image input for `opencode-go/minimax-m4` (read on 2026-12-22);
`opencode models` on 2.6.7 shows no modalities, and no worker has read a screenshot here, so image input in a
worker is `(unverified)`.

### OpenCode limits

- **A paid plan, no free models.** The team's worker agent runs on the OpenCode Go plan,
  `opencode-go/deepseek-v4.1-flash`. Free models (`opencode/*-free`) stop with `provider.free-limit` when their tier
  runs out, so the team does not use them.
- **No automatic model fallback.** When the plan's limit stops a session (`usage limit reached`), nothing switches
  the model. The [worker watch](../tools/README.md#worker-watchsh-run_id-interval_seconds----once-run_id----help)
  reports the error to the Tech-lead, which can also see it with
  `orca orchestration worker-read --dispatch <dispatch-id> --source auto`, and dispatches the unit again on the
  same worktree, on the next provider that takes its kind, or on Claude
  ([order is preference](#when-the-team-uses-them)).
- With `--agent opencode2`, the model is the one the agent config and the most recent pick say, never one the
  Tech-lead passes; `--agent opencode --model` sets it at launch ([start line](#start-an-opencode-worker)).
- `git push` is allowed by the permissions; the prompt and the brief decide whether the worker uses it.

## Accepting a new provider: the smoke test

One dispatch shows that a provider can work as a team worker: it reads its card, reaches the shared memory through
MCP, writes a file, and reports through the Run. Run it once per provider and agent id, before the first real unit,
and again after an upgrade of Orca or of the agent.

1. Finish the provider's setup above, HUMAN steps included.
2. The Tech-lead writes the brief below to `<tech-lead dir>/briefs/smoke-<agent>.md`, with every placeholder filled.
3. The Tech-lead starts the worker on the hub, from `<hub main branch>`, with the provider's start line above and
   the spec `Your brief is the file <absolute brief path>. Read it whole first and follow it exactly.`
4. It waits for the result in its Run mailbox, by [the mailbox rule](../agents/README.md#the-mailbox-rule).

The brief to dispatch:

```markdown
# Brief — smoke test of <agent>

This is a smoke test. Do only the three steps below, in order. Do not read any other file and do not run any
other command. Do not commit, push or open a PR.

1. Read the first 30 lines of `<team repo>/agents/roles/dev-docs/SKILL.md`.
2. Call the Engram MCP tool `mem_context` once, with `project: "<engram project>"`. Use the MCP tool; never the
   `engram` command line.
3. Write `smoke.txt` at the root of your worktree:
   - first line: the first heading of the card you read;
   - then the result of the `mem_context` call, or its exact error;
   - then your agent id and your model id.

Then send exactly one `worker_done` with `--outcome succeeded`, or `--outcome failed` with the exact error, and a
three-sentence body.
```

The provider passes when all of these hold:

- the `worker_done` arrives in the Tech-lead's Run;
- the worker watch ticks the dispatch: `worker-watch.ticks` in `<team dir>/monitors/` has a line for it
  ([logs and state](../tools/README.md#logs-and-state));
- `smoke.txt` holds the card's heading, a `mem_context` result rather than an error, and the agent and model;
- `orca orchestration worker-read --dispatch <dispatch-id> --source auto` shows the MCP tool call, not an `engram`
  command.

Then add the provider to `providers:` and write the env file again. When it fails, keep it out of `providers:` and
keep the exact error. Either way, release the worker with `orca orchestration worker-release --dispatch
<dispatch-id>` and remove its worktree with `orca worktree rm --worktree path:<absolute worktree path> --delete-branch`;
`smoke.txt` is never committed.
