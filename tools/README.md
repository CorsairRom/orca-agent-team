# Tools

Two monitors that run beside the Tech-lead, and the env file they read:

| Piece | What it does | Runs |
| --- | --- | --- |
| [The env file](#writing-the-env-file) | `<team dir>/stack.env`, one per [team](#teams): every value of the stack's config file a bash step needs, as `KEY='value'` lines, plus the conventions file the Tech-lead passes into briefs. The chats and the monitors source it; some keys, such as `MODEL_*`, `PROVIDER_*`, `LANG_*` and `DELIVERY_*`, only the chats read. A chat writes it from the config; nothing parses the YAML locally | Once at install, and after every config change |
| [`pr-monitor.sh`](./pr-monitor.sh) | Polls the pull requests of every repository of the stack and sends the Tech-lead one line per change | In tmux, every 300 s by default |
| [`worker-watch.sh`](./worker-watch.sh) | Reads the newest rows of every live worker of the Tech-lead's Orca Run and tells the Tech-lead, once per error or worker, when a worker stopped on a usage-limit error or cannot be read. Permission prompts and stops without `worker_done` reach the Tech-lead as Orca's own `escalation` messages instead | In tmux, every 20 s by default |

The monitors only read GitHub and Orca. They write to their own state directory and send to the mailbox of the
Tech-lead's Orca Run. They never approve, merge or answer anything, and never run `orca orchestration check`: Orca's
orchestration skill forbids watch scripts because "a script's plain `check` takes your mail", and a script that only
watches an inbox must use `--peek` (`orca orchestration check --help`). Where they fit in the whole setup: the
[setup guide](../docs/setup-guide.md); restarting them after a reboot: [reboot procedure](../docs/reboot.md).

## Requirements

The minimum versions are in the [README](../README.md#prerequisites).

| Dependency | Notes | Used by | Check |
| --- | --- | --- | --- |
| `bash` | | all | `bash --version` |
| `jq` | | all | `jq --version` |
| `gh` | Logged in with read access to every repository of the stack | `pr-monitor.sh` | `gh auth status` |
| Orca CLI | Orca's own CLI, which the monitors [find themselves](#how-the-monitors-find-the-orca-cli). Outside an Orca terminal on Linux it is `orca-ide`: `orca` there is the GNOME screen reader ([gotchas](../docs/gotchas.md#outside-orca-on-linux-orca-is-the-screen-reader)) | both monitors | `orca --version` in an Orca terminal; `orca-ide --version` outside one on Linux |
| `tmux` | Its `new-session` takes `-e` (`man tmux`) | starting the monitors | `tmux -V` |
| `systemd-run` | A systemd user session (Linux). Without it, drop the `systemd-run ...` prefix of the start lines; the dedicated tmux socket still applies | starting the monitors | `systemctl --user is-system-running` |
| `sha1sum` or `shasum` | Either one; Linux ships `sha1sum`, macOS ships `shasum` | `worker-watch.sh` | `command -v sha1sum shasum` |

The monitors use only POSIX `date` and `jq` for timestamps and date math, so they need no GNU tools on macOS. No
YAML parser is needed: the chat that writes the env file reads the config itself.

## Writing the env file

This section is an instruction for a Claude Code chat: the installing chat in step 3 of
[`BOOTSTRAP_PROMPT.md`](../BOOTSTRAP_PROMPT.md#step-3-write-the-env-file), or Ideas or the Tech-lead when the
product owner asks them after a config change ([README](../README.md#configuring-the-stack)). It is the only
description of the env file; every other file links here. The stack's config file describes your own stack, so keep
it out of any public fork of this repository: by default it lives in the hub repository, at
`<hub path>/agents/stack.yaml`.

**1. Read.** Find `<config file>`, the stack's config file: the path the human gives (the installing chat asks for
it in [bootstrap step 2](../BOOTSTRAP_PROMPT.md#step-2-the-config); a stack
[moving to the shared clone](../docs/setup-guide.md#moving-a-stack-to-the-shared-clone) names its new one);
otherwise `STACK_CONFIG_FILE` in the env file you are rewriting; otherwise, such as an env file that sets none,
`<team repo>/config/stack.yaml`. Write it absolute, with `<home>` instead of a leading `~`. Read it whole with the
file tool. Do not use a YAML parser. Every key and
its meaning is documented in [`config/stack.example.yaml`](../config/stack.example.yaml). Find `<home>` with
`echo "$HOME"`; a test run may use a scratch directory as `<home>` instead, and then writes everything below it.
Find `<team id>`: the team id the install prompt names, or `TEAM_ID` in the env file you are rewriting; empty for
the default team ([teams](#teams)).

**2. Validate.** Check every rule below and collect every problem, each as `<key>: <what is wrong>`, such as
`repos[1].kind: one of hub | frontend | backend | docs | infra | other`. A boolean is an unquoted `true` or
`false`; a quoted `"true"` is a string. An integer is unquoted and has no decimals.

| Key | Rule |
| --- | --- |
| the file | A YAML mapping |
| `<team id>` | Empty, or lowercase letters, digits and hyphens only (`[a-z0-9-]+`) |
| `stack.id` | Required; lowercase letters, digits and hyphens only (`[a-z0-9-]+`) |
| `stack.name` | Required; a non-empty string |
| `stack.prds_dir` | Optional; an absolute path, or one starting with `~` |
| `repos` | Required; a non-empty list of mappings; exactly one entry with `kind: hub`; no two entries with the same `name` |
| `repos[i].name`, `.path`, `.main_branch` | Required; non-empty strings |
| `repos[i].remote` | Required; a GitHub `owner/repo`, matching `[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+` |
| `repos[i].kind` | Required; one of `hub`, `frontend`, `backend`, `docs`, `infra`, `other` |
| `hub` | Optional mapping; `prds_dir`, `decisions_dir`, `backlog_file`, `decisions_file`, `strategy_file`, `scope_file`, `requirements_dir`, `discovery_dir`, `design_dir`, `client_material_dir` and `open_questions_file` are optional paths relative to the hub repository: not starting with `/` or `~` |
| `delivery` | Optional mapping; `integration_branch_per_feature` and `owner_merges_main` are optional booleans |
| `conventions` | Optional; a list of non-empty strings, each on one line |
| `memory.engram_project`, `memory.topic_prefix` | Required; non-empty strings |
| `language.owner_conversation`, `.artifacts`, `.app_copy` | Required; non-empty strings |
| `language.app_copy_rules` | Optional; a list of strings |
| `models.<role>.model` | Required for each of `ideas`, `tech_lead`, `senior`, `mid`, `junior`; a non-empty string, a Claude Code model id |
| `models.<role>.effort` | Required for the same five; one of `low`, `medium`, `high`, `xhigh`, `max` |
| `providers` | Optional; a list of mappings. Several entries may share an `agent` when their `model` differs; no two entries share both `agent` and `model`. Absent or `[]` means every worker is Claude |
| `providers[i].agent` | Required; an Orca agent id matching `[a-z0-9-]+`, not `claude` |
| `providers[i].model` | Required; a string, possibly empty (`""`) |
| `providers[i].takes` | Required; a non-empty list, each entry one of `explore`, `docs-draft`, `mechanical`, `ui-fix`, `senior` |
| `orca.chat_ui`, `orca.agent_sleep`, `orca.agent_dashboard` | Optional booleans |
| `monitors.pr_interval_seconds`, `monitors.watch_interval_seconds` | Optional integers, 1 or more |
| `monitors.pr_author` | Optional; a non-empty string |
| `monitors.merged_window_days` | Optional integer, 0 or more |

If there is any problem, write nothing. Tell the human every problem in one message, fix them in
`<config file>` with the human, and start again from step 1.

**3. Write.** With the editor tool, write `<TEAM_DIR>/stack.env` (table below): a first line
`# Written from <config file> by a chat; edit the config, not this file.`, then one `KEY='value'`
line per key, in the order of the table below. Every value is in single quotes; a `'` inside a value is written
`'\''`. Write every path absolute: `<home>` instead of a leading `~`, both in the derived paths and in `repos[].path`.
`<i>` counts the repositories, and the providers, from `0`, in config order. An optional key that is missing
takes the default shown.
Every derived path lies in the team's tree, `TEAM_DIR`, inside the stack's local-share tree
`<home>/.local/share/<stack.id>/` ([durable folders](../docs/setup-guide.md#durable-folders)). The placeholder each key stands for in the docs, and
who fills it, is in the [placeholder table](../agents/README.md#placeholders).

| Keys | Value |
| --- | --- |
| `STACK_ID`, `STACK_NAME` | `stack.id`, `stack.name` |
| `STACK_DIR` | `<home>/.local/share/<stack.id>` |
| `TEAM_ID` | `<team id>`; empty for the default team |
| `TEAM_DIR` | `<STACK_DIR>` for the default team; `<STACK_DIR>/teams/<team id>` for a named team |
| `STACK_ENV_FILE` | `<TEAM_DIR>/stack.env`: this file |
| `BOOTSTRAP_DIR` | `<TEAM_DIR>/bootstrap`: the installing chat's folder |
| `TEAM_REPO` | The absolute path of the clone of this repository whose rules the team follows: its role cards, templates and monitors. At install, the clone the installing chat runs from; on a rewrite, the value of the env file you are rewriting, unless the human names another clone ([one team clone](../docs/setup-guide.md#one-team-clone-for-every-stack)) |
| `STACK_CONFIG_FILE` | `<config file>`: the absolute path of the config file you read in step 1, such as `<home>/src/acme/acme-hub/agents/stack.yaml`. The next rewrite reads the same file |
| `HUB_NAME`, `HUB_PATH`, `HUB_REMOTE`, `HUB_MAIN_BRANCH` | `name`, `path`, `remote` and `main_branch` of the repository of kind `hub` |
| `HUB_PRDS_DIR`, `HUB_DECISIONS_DIR`, `HUB_BACKLOG_FILE` | `hub.prds_dir`, `hub.decisions_dir`, `hub.backlog_file`, relative to `HUB_PATH`; default `docs/prd`, `docs/decisions`, `BACKLOG.md`. A named team inserts `-<team id>` before the extension of the backlog file, such as `BACKLOG-<team id>.md`: each Tech-lead is the only writer of its own backlog |
| `HUB_STRATEGY_FILE`, `HUB_SCOPE_FILE`, `HUB_DECISIONS_FILE` | `hub.strategy_file`, `hub.scope_file`, `hub.decisions_file`, relative to `HUB_PATH`; default empty, and the agents skip a document whose key is empty. `HUB_DECISIONS_FILE` keeps every decision in one file (ADR-001 to ADR-n); when it is set, it wins and `HUB_DECISIONS_DIR` is not used |
| `HUB_REQUIREMENTS_DIR`, `HUB_DISCOVERY_DIR`, `HUB_DESIGN_DIR`, `HUB_CLIENT_MATERIAL_DIR`, `HUB_OPEN_QUESTIONS_FILE` | `hub.requirements_dir`, `hub.discovery_dir`, `hub.design_dir`, `hub.client_material_dir`, `hub.open_questions_file`, relative to `HUB_PATH`; default empty, and the agents skip a document whose key is empty ([project documentation](../docs/setup-guide.md#project-documentation-and-prds)) |
| `PRDS_DIR` | `stack.prds_dir`, with `<home>` for a leading `~`, such as `<home>/.local/share/<stack.id>/prd`: the folder of the PRDs, Ideas' internal hand-off to the Tech-lead, outside the project's documentation. When it is unset, `<HUB_PATH>/<HUB_PRDS_DIR>`: a stack installed before `stack.prds_dir` keeps its PRDs in the hub |
| `DELIVERY_INTEGRATION_BRANCH_PER_FEATURE`, `DELIVERY_OWNER_MERGES_MAIN` | `delivery.integration_branch_per_feature`, `delivery.owner_merges_main`: `true` or `false`; default `true` |
| `REPO_COUNT` | The number of entries of `repos` |
| `REPO_<i>_NAME`, `REPO_<i>_PATH`, `REPO_<i>_REMOTE`, `REPO_<i>_MAIN_BRANCH`, `REPO_<i>_KIND` | The five keys of `repos[<i>]`, for every `<i>` from `0` to `REPO_COUNT - 1` |
| `PR_MONITOR_REPOS` | Every `repos[].remote`, space-separated, in config order, each once |
| `ENGRAM_PROJECT`, `TOPIC_PREFIX` | `memory.engram_project`, `memory.topic_prefix` |
| `LANG_OWNER_CONVERSATION`, `LANG_ARTIFACTS`, `LANG_APP_COPY` | `language.owner_conversation`, `.artifacts`, `.app_copy` |
| `APP_COPY_RULES` | `language.app_copy_rules`, one rule per line inside the quotes; default empty |
| `MODEL_<ROLE>`, `EFFORT_<ROLE>` | `models.<role>.model` and `.effort`, for `<ROLE>` `IDEAS`, `TECH_LEAD`, `SENIOR`, `MID`, `JUNIOR` (`models.ideas`, `models.tech_lead`, `models.senior`, `models.mid`, `models.junior`) |
| `PROVIDER_COUNT` | The number of entries of `providers`; default `0` |
| `PROVIDER_<i>_AGENT`, `PROVIDER_<i>_MODEL`, `PROVIDER_<i>_TAKES` | `agent`, `model` and `takes` of `providers[<i>]`, for every `<i>` from `0` to `PROVIDER_COUNT - 1`; `takes` space-separated, in config order, each one of `explore`, `docs-draft`, `mechanical`, `ui-fix`, `senior`. `<i>` keeps the config's order, which is the preference order: the lowest `<i>` that takes a kind is its primary ([Tech-lead, Providers](../agents/roles/tech-lead/SKILL.md#providers)) |
| `ORCA_CHAT_UI`, `ORCA_AGENT_SLEEP`, `ORCA_AGENT_DASHBOARD` | `orca.chat_ui`, `orca.agent_sleep`, `orca.agent_dashboard`; default `true`, `false`, `true` |
| `IDEAS_DIR`, `TECH_LEAD_DIR` | `<TEAM_DIR>/ideas`, `<TEAM_DIR>/tech-lead`: the durable folders of Ideas and the Tech-lead |
| `IDEAS_WORKTREE_NAME`, `TECH_LEAD_WORKTREE_NAME` | `Ideas` and `Tech-lead` for the default team; `Ideas-<team id>` and `Tech-lead-<team id>` for a named team: the names of the two hub worktrees |
| `IDEAS_RUN_ID_FILE`, `TECH_LEAD_RUN_ID_FILE` | `<IDEAS_DIR>/run-id.txt`, `<TECH_LEAD_DIR>/run-id.txt` |
| `RUN_ID_FILE` | The same as `TECH_LEAD_RUN_ID_FILE`: the Run the monitors send to |
| `CONVENTIONS_FILE` | `<TECH_LEAD_DIR>/conventions.txt` |
| `MONITOR_DIR` | `<TEAM_DIR>/monitors`: state and logs of both monitors; the monitors stop without it |
| `TMUX_PREFIX` | `<stack.id>` for the default team; `<stack.id>-<team id>` for a named team: the monitors run in the tmux sessions `<TMUX_PREFIX>-pr-monitor` and `<TMUX_PREFIX>-worker-watch` |
| `INVENTORY_TOPIC` | `<prefix>/agents/tech-lead-inventory` for the default team; `<prefix>/agents/<team id>/tech-lead-inventory` for a named team: the Engram topic of the Tech-lead's inventory |
| `IDEAS_STATUS_TOPIC` | `<prefix>/agents/ideas-status` for the default team; `<prefix>/agents/<team id>/ideas-status` for a named team: the Engram topic of Ideas' status note |
| `PR_MONITOR_BRANCHES_FILE` | `<TECH_LEAD_DIR>/branches.txt`: the team's integration branches; when the file exists, the PR monitor reports only their PRs ([teams](#teams)) |
| `PR_INTERVAL_SECONDS`, `WATCH_INTERVAL_SECONDS` | `monitors.pr_interval_seconds`, `monitors.watch_interval_seconds`; default `300`, `20` |
| `PR_MONITOR_AUTHOR`, `PR_MONITOR_MERGED_DAYS` | `monitors.pr_author`, `monitors.merged_window_days`; default `@me`, `2` |

Then write the conventions file, `CONVENTIONS_FILE`: the `conventions` list, one convention per line, without
quotes; an empty file when the list is empty or missing. The Tech-lead pastes its lines into every brief.

**4. Read back.** Run, with the path you wrote:

```bash
bash -c 'set -eu; . "$1"; for k in STACK_ID TEAM_ID STACK_DIR TEAM_DIR STACK_ENV_FILE BOOTSTRAP_DIR TEAM_REPO STACK_CONFIG_FILE HUB_PATH HUB_MAIN_BRANCH HUB_BACKLOG_FILE HUB_STRATEGY_FILE HUB_SCOPE_FILE HUB_DECISIONS_FILE HUB_REQUIREMENTS_DIR HUB_DISCOVERY_DIR HUB_DESIGN_DIR HUB_CLIENT_MATERIAL_DIR HUB_OPEN_QUESTIONS_FILE PRDS_DIR REPO_COUNT MODEL_IDEAS EFFORT_IDEAS MODEL_TECH_LEAD EFFORT_TECH_LEAD PROVIDER_COUNT IDEAS_DIR TECH_LEAD_DIR IDEAS_WORKTREE_NAME TECH_LEAD_WORKTREE_NAME IDEAS_RUN_ID_FILE TECH_LEAD_RUN_ID_FILE RUN_ID_FILE CONVENTIONS_FILE MONITOR_DIR TMUX_PREFIX INVENTORY_TOPIC IDEAS_STATUS_TOPIC PR_MONITOR_BRANCHES_FILE; do printf "%s=%s\n" "$k" "${!k}"; done
  for ((i = 0; i < REPO_COUNT; i++)); do p="REPO_${i}_PATH"; r="REPO_${i}_REMOTE"; k="REPO_${i}_KIND"; printf "%s %s %s\n" "${!k}" "${!r}" "${!p}"; done
  for ((i = 0; i < PROVIDER_COUNT; i++)); do a="PROVIDER_${i}_AGENT"; m="PROVIDER_${i}_MODEL"; t="PROVIDER_${i}_TAKES"; printf "provider %s model=%s takes=%s\n" "${!a}" "${!m}" "${!t}"; done
  cat "$CONVENTIONS_FILE"' _ <TEAM_DIR>/stack.env
```

**Expected:** the file sources with no error; every value matches `<config file>` and `<team id>`, and
`HUB_STRATEGY_FILE`, `HUB_SCOPE_FILE`, `HUB_DECISIONS_FILE`, `HUB_REQUIREMENTS_DIR`, `HUB_DISCOVERY_DIR`,
`HUB_DESIGN_DIR`, `HUB_CLIENT_MATERIAL_DIR` and `HUB_OPEN_QUESTIONS_FILE` are empty when the config leaves them out;
every path is absolute and lies under `TEAM_DIR`, except `TEAM_REPO`, `STACK_CONFIG_FILE`, `HUB_PATH`, `PRDS_DIR`
(under `STACK_DIR`, or in the hub when `stack.prds_dir` is unset), the repositories and the `HUB_*_FILE` and
`HUB_*_DIR` values, which are relative to `HUB_PATH`; one line per repository and one per provider; the conventions
file holds the `conventions` list. On a mismatch, fix the
file and read it back again. Then show the human the output.

Edit the configuration, not these two files: they are written again after every config change.

An env file written before [teams](#teams) existed lacks `TEAM_ID`, `TEAM_DIR`, `TMUX_PREFIX` and the other
per-team keys. Write it again, with an empty `<team id>`, before the next resume: the checklists check for `TEAM_DIR`.

An env file without `STACK_CONFIG_FILE` keeps working: nothing at run time reads the config. Its next rewrite reads
`<team repo>/config/stack.yaml`, as step 1 says, and records that path.

An env file without `HUB_STRATEGY_FILE`, `HUB_SCOPE_FILE` and `HUB_DECISIONS_FILE` keeps working: the agents skip the
strategy and the scope, and keep decisions in `HUB_DECISIONS_DIR`. An env file without `HUB_REQUIREMENTS_DIR`,
`HUB_DISCOVERY_DIR`, `HUB_DESIGN_DIR`, `HUB_CLIENT_MATERIAL_DIR` and `HUB_OPEN_QUESTIONS_FILE` keeps working too: the
agents skip those documents.

An env file without `PRDS_DIR` keeps working: the agents read and write the PRDs in `$HUB_PATH/$HUB_PRDS_DIR`, as
before. Its next rewrite records that folder as `PRDS_DIR`, unless the config sets `stack.prds_dir`.

## How the monitors read their settings

Each monitor reads the env file named by `STACK_ENV_FILE`. A variable already set in the environment wins over the
same key in the env file, and the script-specific variables in the tables below win over the generic keys. Every
default is generic: there is no built-in repository list, Run id file or state directory. A missing
`STACK_ENV_FILE`, an env file that sets no `MONITOR_DIR`, or any other missing required value stops the script with
exit status `2` and a message naming the variable. `--help` needs none of them.

Both monitors reach the Tech-lead the same way: an `orca orchestration send --to run:<id> --type status` message to
the mailbox of the Run whose id is in `RUN_ID_FILE`, read again on every send. The subject starts with
`[PR monitor]` or `[Worker watch]`: the subject carries the source. The sender Orca records is the identity the
tmux session was started with, the Tech-lead's ([Start](#start);
[gotchas](../docs/gotchas.md#a-tmux-session-sends-under-the-identity-it-was-started-with)).

The message wakes the idle Tech-lead chat: Orca gives it to the chat as its next prompt. Observed on Orca 1.4.316
with a throwaway idle chat whose own `ORCA_*` variables sent `--type status` to its own Run, as the monitors do,
both by hand and through `pr-monitor.sh --notify`. `orchestration send --help` says "Status never wakes"; its notes
apply that to a worker's status to its own coordinator and to a bot's status to another bot, which Orca records
instead of delivering. A chat's status to a Run, its own or a peer's, still wakes the Run's idle chat (observed on
1.4.316).

### How the monitors find the Orca CLI

Each monitor takes the first of these, and never runs a candidate to tell:

1. `ORCA_BIN`, when set;
2. `ORCA_CLI_COMMAND`, which Orca sets in its chats and which the [start lines](#start) pass on with the other
   `ORCA_*` variables;
3. `orca-ide` on the `PATH`;
4. `orca` on the `PATH`, unless it is the same file as `/usr/bin/orca` or `/bin/orca`, where Linux packages install
   the GNOME Orca screen reader ([gotchas](../docs/gotchas.md#outside-orca-on-linux-orca-is-the-screen-reader)). On
   macOS Orca's CLI is `orca`, and this step finds it.

When none is found, the monitors run `orca-ide`, which fails: the PR monitor logs `orca-ide: command not found` and
keeps the line in `pending.txt`, and the worker watch lists no worker.

## Start

The Tech-lead chat writes its Run id file in its first turn, from its own chat, after it creates its Run (its
after-start checklist does this):

```bash
. ~/.local/share/acme/stack.env
mkdir -p "$TECH_LEAD_DIR"
orca orchestration run-current --json | jq -r '.result.runId' > "$TECH_LEAD_RUN_ID_FILE"
```

On Orca 1.4.246 `run-current --json` returns `{"ok":true,"result":{"runId":"run_…","objective":"…"}}`: the id is at
`.result.runId`, and `.result.run` does not exist. Check the file holds one id, not `null`.

The Tech-lead chat starts both monitors, detached in tmux, so they outlive its process. It starts them, not the
installing chat, because a monitor sends under the Orca identity of the chat that started it, and the installing
chat is closed after the install. They may start before the Run id file exists: until it does, the PR monitor keeps
its lines in `pending.txt` and the worker watch ticks `no-run-id`.

A tmux session takes its environment from the tmux server, which holds the environment of whoever started the
server, possibly another chat ([gotchas](../docs/gotchas.md#a-tmux-session-sends-under-the-identity-it-was-started-with)).
So the start lines pass every `ORCA_*` variable of the starting chat with `tmux new-session -e`, and the settings
go inside the tmux command, because an `export` in another shell does not reach a tmux session. The sessions are
named `<TMUX_PREFIX>-pr-monitor` and `<TMUX_PREFIX>-worker-watch`, and they run on their own tmux server, on the socket
named `<TMUX_PREFIX>` (`tmux -L`), started inside a systemd user scope: a `tmux kill-server` on the default socket, or
the end of the starting chat's process tree, then leaves them running
([gotchas](../docs/gotchas.md#a-kill-server-on-the-default-tmux-socket-takes-the-monitors-with-it)). Every `tmux`
command for them takes `-L <TMUX_PREFIX>`; a plain `tmux ls` does not list them. With the example stack `acme`, these lines stop any
copy already running and start both; every value comes from the env file. They need bash, so they run as
`bash -c '...'` whatever the chat's shell is:

```bash
bash -c '
. ~/.local/share/acme/stack.env
orca_env=(); while IFS= read -r v; do orca_env+=(-e "$v"); done < <(env | grep "^ORCA_")
T="tmux -L $TMUX_PREFIX"
$T kill-session -t "$TMUX_PREFIX-pr-monitor" 2>/dev/null; $T kill-session -t "$TMUX_PREFIX-worker-watch" 2>/dev/null
systemd-run --user --scope --quiet --unit="$TMUX_PREFIX-monitors-$(date +%s)" \
  $T new-session -d -s "$TMUX_PREFIX-pr-monitor" "${orca_env[@]}" "STACK_ENV_FILE=\"$STACK_ENV_FILE\" \"$TEAM_REPO/tools/pr-monitor.sh\""
$T new-session -d -s "$TMUX_PREFIX-worker-watch" "${orca_env[@]}" "STACK_ENV_FILE=\"$STACK_ENV_FILE\" \"$TEAM_REPO/tools/worker-watch.sh\""
$T ls
'
```

Started without a `<run_id>`, the worker watch watches the Run whose id is in `RUN_ID_FILE`, re-read on every tick,
so writing a new id there switches both monitors without a restart.

### Check them without sending anything

```bash
. ~/.local/share/acme/stack.env
tmux -L "$TMUX_PREFIX" ls                                               # → acme-pr-monitor and acme-worker-watch
STACK_ENV_FILE="$STACK_ENV_FILE" "$TEAM_REPO/tools/pr-monitor.sh" --once      # → one JSON snapshot; sends nothing
STACK_ENV_FILE="$STACK_ENV_FILE" "$TEAM_REPO/tools/worker-watch.sh" --once    # → one "tick" line per live worker; sends nothing
```

`--once` on the worker watch prints `tick no-run-id` while `RUN_ID_FILE` is missing or empty. A first run of the PR
monitor writes `state.json` and notifies nothing; it reports changes from the second poll on.

### The alive check

To prove the delivery path end to end, send one test line to the Tech-lead's mailbox from inside the PR monitor's
tmux session, so it carries the session's identity (this one does send):

```bash
. ~/.local/share/acme/stack.env
tmux -L "$TMUX_PREFIX" new-window -d -t "$TMUX_PREFIX-pr-monitor" "STACK_ENV_FILE=\"$STACK_ENV_FILE\" \"$TEAM_REPO/tools/pr-monitor.sh\" --notify 'alive check'"
sleep 5; tail -n 1 "$MONITOR_DIR/monitor.log"                             # → the orchestration send receipt
```

Expected: `[PR monitor] alive check` arrives in the Tech-lead's mailbox.

### Check the sender

The alive check must carry the Tech-lead's identity. Compare its sender with the sender of the Tech-lead's own
`[Tech-lead] ready` message sent to Ideas:

```bash
. <env file>
orca orchestration inbox --limit 100 --json | jq -c --arg tl "run:$(cat "$TECH_LEAD_RUN_ID_FILE")" --arg ideas "run:$(cat "$IDEAS_RUN_ID_FILE")" '.result.messages as $m | [first($m[] | select(.to == $tl and (.subject | startswith("[PR monitor] alive check")))), first($m[] | select(.to == $ideas and (.subject | startswith("[Tech-lead] ready"))))] | map({id, from, subject})'
```

Since Orca 1.4.246 `inbox` lists the messages under `.result.messages`, newest first, and, without `--terminal` or
`--run`, holds the mail of every Run on the Orca. Each message carries `id`, `type`, `from`, `to` (`run:<run id>`),
`subject`, `handled` and `body`. On Orca 1.4.316 the concise row has no whole `payload`: "Rows preview each body in
200 characters and keep only payload ids; --full prints them whole" (`orca orchestration inbox --help`). Observed on
1.4.316: a `worker_done` or `question` row carries a `payload` with only `taskId` and `dispatchId`, and a `status`
or `handoff` row none. The query takes the newest alive check sent to the Tech-lead's Run and the newest
`[Tech-lead] ready` sent to Ideas' Run, so another team's mail does not show; it reads no `payload`. With `--full`
each row is Orca's stored record instead (observed on 1.4.258, 1.4.280 and 1.4.316): `from_handle` and `to_handle`
in place of `from` and `to`, `read` in place of `handled`, the whole `body`, and the whole `payload`, such as an
`outcome` or a `stopReason`, as a JSON string, among other fields.

Expected: one line each, with the same `from`. For a chat it is `orca_session_id:<its ORCA_AGENT_SESSION_ID>`, which
`echo "$ORCA_AGENT_SESSION_ID"` prints in the Tech-lead's chat (observed on Orca 1.4.258). Another sender means the
sessions carry another identity, such as the `ORCA_TERMINAL_HANDLE` of whoever started the tmux server: the
Tech-lead starts them again with the start lines above. A send refused with `no_active_sender_terminal` ("Could not
determine the calling terminal for this orchestration command. …") means the session has no `ORCA_*` variable at
all. Whether a Tech-lead identity still sends after the Chat UI's idle sweep has stopped its process is
`(unverified)`; the Tech-lead's checklist restarts the monitors on every resume, and the alive check tells.

## Reference

### `pr-monitor.sh [interval_seconds] | --once | --notify <message> | --help`

| Variable | Fallback, then default | Meaning |
| --- | --- | --- |
| `STACK_ENV_FILE` | required | The env file it reads |
| first argument | `PR_INTERVAL_SECONDS`, `300` | Seconds between polls |
| `PR_MONITOR_REPOS` | required | Space-separated `owner/repo` list it polls |
| `PR_MONITOR_AUTHOR` | `@me` | `gh pr list --author` filter: the PRs opened by the `gh` account |
| `PR_MONITOR_MERGED_DAYS` | `2` | A merged PR stays in the snapshot this many days |
| `PR_MONITOR_BRANCHES_FILE` | none | When set and the file exists, only PRs whose base or head branch is a line of the file are kept |
| `MONITOR_DIR` | required | Where `state.json`, `monitor.log` and `pending.txt` live |
| `RUN_ID_FILE` | `TECH_LEAD_RUN_ID_FILE` | The file holding the Run id it sends to; required except with `--once` |
| `ORCA_BIN` | `ORCA_CLI_COMMAND`, then `orca-ide`, then `orca` unless it is the screen reader ([lookup](#how-the-monitors-find-the-orca-cli)) | Orca CLI |

What it watches: per repository, `gh pr list --author <author> --state all --limit 40`, keeping open PRs and PRs
merged within the window, and, when `PR_MONITOR_BRANCHES_FILE` names an existing file, only the PRs whose base or
head branch is listed in it ([teams](#teams)). It diffs each snapshot against `state.json` and sends one `[PR monitor] ...` line per
poll with every change: `NEW <repo>#<n> <state> -> <base>`, `state A->B`, `ready for review` / `back to draft`,
`review decision A->B`, `new review (<state>)`, `<n> new comment(s)`.

- `--once` prints one snapshot as JSON and exits; it sends nothing.
- `--notify <message>` sends one line to the Tech-lead's Run, the same way a change is sent, and exits.
- When the line cannot be delivered (a missing or empty Run id file, or a failed send), it goes to `pending.txt`
  and is sent with the next change, prefixed `(delayed)`.
- `gh pr list --author` does not fail on a repository that does not exist or that `gh` cannot see: it returns no
  PRs `(unverified)`. Check every `owner/repo` once with `gh repo view <owner/repo>`.

### `worker-watch.sh [<run_id> [interval_seconds]] | --once [<run_id>] | --help`

| Variable | Fallback, then default | Meaning |
| --- | --- | --- |
| `STACK_ENV_FILE` | required | The env file it reads |
| first argument | the id in `RUN_ID_FILE` when empty or omitted | The Orca Run whose workers it watches |
| second argument | `WATCH_INTERVAL_SECONDS`, `20` | Seconds between ticks |
| `MONITOR_DIR` | required | Where `worker-watch.seen`, `worker-watch.log` and `worker-watch.ticks` live |
| `RUN_ID_FILE` | `TECH_LEAD_RUN_ID_FILE` | The file holding the Run id it sends to, and watches when no `<run_id>` is given; required except with `--once <run_id>` |
| `WATCH_LIMIT_PATTERNS` | none | Newline-separated extended regexes of usage-limit errors, matched case-insensitively and added to the defaults below |
| `ORCA_BIN` | `ORCA_CLI_COMMAND`, then `orca-ide`, then `orca` unless it is the screen reader ([lookup](#how-the-monitors-find-the-orca-cli)) | Orca CLI |

Every tick it lists the Run's workers (`orca orchestration worker-list --run <run_id> --json --full`, status
`dispatched`). It needs `--full`: since Orca 1.4.246 `--json` alone prints a concise view without
`dispatchStatus`, and the watch would then see no worker and report nothing. For each live worker it reads the
newest two pages with `orca orchestration worker-read --dispatch <dispatch-id> --source auto`. Between ticks it
keeps the cursor of the last page it read, because the cursor after the newest page is refused as invalid
`(unverified)`. Before it matches, it drops these header lines that `worker-read` prints above the rows:
`Source:`, `Worker:`, `Archived:`, `Terminal liveness:`, `Agent liveness:`, `Continuation cursor (...):` and
`Warning:` (observed on Orca 1.4.316). Other header lines, such as `Source exact:`, `Fallback reason:`,
`Content complete:` and `Clipping:`, are kept and matched like rows.

- Usage limit: it looks for a line matching a default or a `WATCH_LIMIT_PATTERNS` pattern. It notifies once per
  worker and line with `[worker watch] <dispatch-id> stopped on a usage limit: <the matched line, 200 characters at
  most>`, and ticks `limit-HIT`; otherwise it ticks `no-limit`. It reports the error and changes nothing; the
  Tech-lead dispatches the unit again on the next provider that takes its kind, or on Claude
  ([providers](../docs/providers.md#when-the-team-uses-them)). A line that only quotes
  a pattern, such as a transcript of a worker editing this script, also matches.
- `worker-read` fails: it never skips the worker silently. It ticks `unobservable` and notifies once per dispatch
  with `[worker watch] <dispatch-id> cannot be observed (worker-read failed)` and the `worker-read` line to read it
  by hand.

It does not look for permission prompts, for workers that stopped or exited without `worker_done`, or for request
errors: Orca sends the coordinator its own `escalation` for each, with a `stopReason` in its payload:

- `finished`: the worker ended its turn without `worker_done` (subject "Worker stopped without reporting"; observed
  on Orca 1.4.258 and 1.4.280). The Dispatch is still open, and the body ends with the worker's last output and a
  `worker-read` line.
- `needs-input`, with an `approval`: a prompt only a person can allow (subject "Worker is waiting for permission";
  observed on 1.4.258). Once it is answered, Orca sends a `status` "Worker approval answered" with the decision; a
  deny reason goes to the worker as a message.
- `exited`: the agent process exited (subject "Worker exited without reporting"; observed on 1.4.280, one second
  after the process was killed). The Dispatch stays open and a `send` restarts a chat worker with its history.
  `lost`: Orca lost the worker (`orca skills get orchestration --full`).

The release notes add, untested here: "Worker stopped on an error without reporting" for a chat worker's failed
request (1.4.268), "Worker hit its usage limit" for a terminal Claude worker and "Worker exited without reporting"
for a terminal agent that exits while its terminal stays open (1.4.271), "Worker is waiting on the model" after
10 minutes without a reply (1.4.272), a chat worker's usage limit, once, with when to act (1.4.282), "Worker lost
without reporting" when a person closes a running chat worker (1.4.282), and one more follow-up for a chat worker
still silent after two hours (1.4.309). The Tech-lead handles them all as its
[Run section](../agents/roles/tech-lead/SKILL.md#run) says.

Orca now reports most usage limits itself: a terminal Claude worker's since 1.4.271, and a chat worker's since
1.4.282 (stablyai/orca PR #51228; for workers on a paired machine since 1.4.313), with when Orca continues the worker
or when the limit resets. Since 1.4.291 it can also move an agent that runs out of usage to the next saved account,
when the human turns on "Switch accounts automatically" (Settings → Agents → AI Provider Accounts). None of these
covers the team's OpenCode worker: an `opencode2` worker runs in a terminal on the OpenCode Go plan, not on a free
model, and nothing escalates the plan's `usage limit reached`. The watch stays for it, and keeps watching every live
worker as before: it names the matched limit line, so the Tech-lead knows to dispatch again on another provider,
and Orca's `finished` escalation shows only the start of the worker's last output (observed on 1.4.280). When a
watch notice and an Orca escalation arrive for the same dispatch, they are one event. The watch also reports a
worker `worker-read` cannot read.

The watch only sees workers that are alive at a tick. A worker that starts and finishes between two ticks is never
ticked, and needs no watch: its `worker_done` or Orca's escalation reaches the Tech-lead.

Default usage-limit patterns, extended regexes, matched case-insensitively:

| Pattern | Source |
| --- | --- |
| `usage limit reached` | OpenCode 2.2.2 (OpenCode Go) |
| `hit your (usage )?limit` | Claude Code `(unverified)` |
| `RESOURCE_EXHAUSTED`, `Quota exceeded` | Gemini quota errors `(unverified)` |

Set `WATCH_LIMIT_PATTERNS` in the env file as a multi-line value, one regex per line; blank lines are ignored.

## Logs and state

All in `MONITOR_DIR`, `<team dir>/monitors`, outside every repository:

| File | Written by | Holds |
| --- | --- | --- |
| `state.json` | PR monitor | The last snapshot, the base of the next diff |
| `monitor.log` | PR monitor | Every change sent, every failed snapshot, the output of each send |
| `pending.txt` | PR monitor | Lines not delivered yet; emptied after a delayed send succeeds |
| `worker-watch.ticks` | worker watch | One line per worker per tick: `limit-HIT` for a worker whose rows match a usage-limit pattern, `no-limit` otherwise, `unobservable` when `worker-read` fails; `no-run-id` for a tick with no Run to watch; trimmed to 2000 lines |
| `worker-watch.cursor.<dispatch-id>`, `worker-watch.tail.<dispatch-id>` | worker watch | The last `worker-read` cursor and newest rows of one worker |
| `worker-watch.log` | worker watch | Every notification and the output of each send, including a failed or skipped send |
| `worker-watch.seen` | worker watch | Keys of usage-limit errors and unobservable workers already notified |

## Stop and restart

```bash
tmux -L acme kill-session -t acme-pr-monitor
tmux -L acme kill-session -t acme-worker-watch
```

A named team's sessions and socket carry its `TMUX_PREFIX`, such as `tmux -L acme-billing` and `acme-billing-pr-monitor`.

Both die on reboot and nothing restarts them: the Tech-lead restarts them with the start commands above, as part
of the [reboot procedure](../docs/reboot.md). After a configuration change, follow
[Configuring the stack](../README.md#configuring-the-stack) in the README. A new Tech-lead Run needs no restart: writing its id to `RUN_ID_FILE` is enough.
Keeping `state.json` across a restart avoids a burst of `NEW` lines.

## Teams

One stack can run several teams at once, each with its own Ideas, Tech-lead, Runs, monitors and backlog, so that
two large features do not share one product-owner queue or one Tech-lead context
([setup guide](../docs/setup-guide.md#several-teams-on-one-stack)). A team is chosen when its env file is written:

- **The default team** has an empty `<team id>`. Its paths, worktree names and tmux sessions are the ones every
  example in these docs shows.
- **A named team** has a `<team id>` such as `billing`. Everything that belongs to one team is derived from it:
  `TEAM_DIR`, the worktree names, `TMUX_PREFIX`, `INVENTORY_TOPIC`, `IDEAS_STATUS_TOPIC` and the backlog file. The stack's
  config file (`STACK_CONFIG_FILE`), the Engram project, the PRD folder (`PRDS_DIR`) and the rest of the hub's
  documentation stay shared.

The PR monitor polls with `--author`, which is the same `gh` account for every team. So a Tech-lead that is not
alone on the stack keeps `PR_MONITOR_BRANCHES_FILE`: the feature branches its PRs target or come from, one per
line. A named team's Tech-lead creates the file, empty, on its first start; while it is empty, its monitor reports
nothing. A team whose file does not exist sees every PR of the account, as before.

## Continuous integration

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on every pull request and on every push to `main`:

- **shellcheck** v0.11.0 and `bash -n` on `tools/*.sh`. Run them locally with `shellcheck tools/*.sh`.
- **Example config**: yq v4.54.1, downloaded on the runner only, checks that `config/stack.example.yaml` parses,
  has exactly one repository of kind `hub`, and has every key the [env file table](#writing-the-env-file) maps,
  except the optional `stack.prds_dir` and the `hub` keys `decisions_file`, `strategy_file`, `scope_file`,
  `requirements_dir`, `discovery_dir`, `design_dir`, `client_material_dir` and `open_questions_file`, which the
  example leaves commented out and CI does not check.
  It also checks `providers`: each entry has `agent`, `model` and `takes`, and every `takes` value is one of
  `explore`, `docs-draft`, `mechanical`, `ui-fix` and `senior`.
  Nothing validates a config locally: the chat that writes the env file does.
- **Monitors**: both print their `--help`.
- shellcheck and yq are downloaded from their releases and checked against pinned SHA-256 sums; actions are pinned
  to commits. The workflow uses no secrets.
- **Markdown links**: lychee, through `lycheeverse/lychee-action` pinned to a commit, checks every link in
  `*.md` offline: relative paths and anchors inside the repository, not external URLs.
