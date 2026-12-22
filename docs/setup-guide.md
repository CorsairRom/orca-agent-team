# Setup guide

How the agent team is built on a machine, with the reasons behind each step: the Ideas chat, the Tech-lead chat and
its workers, the monitors, the memory, and how a feature runs from a request to the integration PRs.
[`BOOTSTRAP_PROMPT.md`](../BOOTSTRAP_PROMPT.md) executes the same build as checkable steps, from the Orca chat the
human asks to install the team; this guide is the reference it relies on.

The rules themselves live in the documents below, and those win where they say more:

| Document | Holds |
| --- | --- |
| [`agents/README.md`](../agents/README.md) | The operating manual: lifecycle, roles, delivery, quick path |
| [`agents/team-conventions.md`](../agents/team-conventions.md) | Rules for everything an agent writes |
| [`agents/roles/`](../agents/roles/) | One card per role: [Ideas](../agents/roles/ideas/SKILL.md), the [Tech-lead](../agents/roles/tech-lead/SKILL.md), the [reviewer](../agents/roles/reviewer/SKILL.md), [QA](../agents/roles/qa/SKILL.md) and one developer card per repository kind |
| [`agents/templates/`](../agents/templates/) | PRD, the project's documentation (strategy, scope, backlog, architecture decisions, requirements, use cases, user stories, discovery, open questions), brief, worker report, test plan, and the after-start checklists of [Ideas](../agents/templates/after-start-ideas.md) and the [Tech-lead](../agents/templates/after-start-tech-lead.md) |
| [`tools/README.md`](../tools/README.md) | The env file, the PR monitor and the worker watch |
| [`docs/delivery-model.md`](./delivery-model.md) | The default workflow: integration branches, work-unit PRs, who merges |
| [`docs/gotchas.md`](./gotchas.md) | Known gotchas |
| [`docs/providers.md`](./providers.md) | Optional workers on other agents, such as Antigravity or OpenCode v2 |
| [`docs/reboot.md`](./reboot.md) | Reboot and reopen |

Ideas and the Tech-lead are Claude Code sessions in Orca chats, each the top-level coordinator of its
own Run, and they talk only through those Runs' mailboxes. The `orca` commands match `--help` on the minimum Orca
version in the [README](../README.md#prerequisites); anything the help does not confirm is marked `(unverified)`.

## Placeholders

Every `<...>` in this guide, its meaning, who fills it and when, is in the
[placeholder table](../agents/README.md#placeholders).

## What you are building

```
product owner ── talks only to Ideas
 └─ Ideas · Claude Code in an Orca chat, hub worktree "Ideas"
      ├─ its own Run: a mailbox, id in <ideas dir>/run-id.txt
      ├─ its own Claude subagents: read-only research
      └─ Run-to-Run mail (orca orchestration send --to run:<peer run id>), never a worker relation
          └─ Tech-lead · Claude Code in an Orca chat, hub worktree "Tech-lead", a child worktree of "Ideas"
               ├─ its own standing Run, reused across features, id in <tech-lead dir>/run-id.txt:
               │    workers started with worker-start --worktree new-child, one worktree per work unit
               ├─ tmux: PR monitor        → PR changes to the Tech-lead's Run mailbox
               └─ tmux: worker watch      → usage-limit stops and unreadable workers to the Tech-lead's Run mailbox
Shared memory: Engram, project memory.engram_project, read and written by every chat
```

**Why two coordinators.** The team was designed when Orca's nesting depth was 1, so the Tech-lead could not be a
dispatched worker of Ideas. Orca 1.4.251 and later allow nested workers, and the team keeps the design: both are
top-level coordinators with their own Runs, and they talk Run to Run
([gotchas](./gotchas.md#workers-may-start-their-own-workers)).

**Why a separate installing chat.** A Run is bound to the session that created it
([gotchas](./gotchas.md#a-run-is-bound-to-the-session-that-created-it)). The chat that installs the team launches
Ideas and the Tech-lead as fresh chats, and each creates its own Run in its first turn. The installing chat is
neither of them.

## Prerequisites

The tools and their minimum versions are in the [README](../README.md#prerequisites). How to get the ones that need
more than a package manager:

| Need | Check | If missing |
| --- | --- | --- |
| Orca desktop app and CLI | `orca --version`; `orca status --json`, in an Orca terminal. Outside one on Linux, `orca-ide` instead: `orca` there is the GNOME screen reader ([gotchas](./gotchas.md#outside-orca-on-linux-orca-is-the-screen-reader)) | Install the Orca app for the platform from [its project](https://github.com/stablyai/orca). Then read `orca skills get orchestration --full` once: it is the full reference for Runs, workers and messages, matched to the installed version |
| Claude Code | `claude --version` | Anthropic's installer, `curl -fsSL https://claude.ai/install.sh \| bash` `(unverified)`, then log in |
| `gh`, logged in, with access to every repository of the config | `gh auth status`; `gh repo view <owner/repo>` per repository | `https://cli.github.com`, then `gh auth login` |
| `git`, `tmux`, `jq` | `git --version; tmux -V; jq --version` | The OS package manager |
| Engram as Claude's MCP server | `engram version`; `claude mcp list` | [Engram](#engram) below |
| Local clones | `git -C <path> rev-parse --abbrev-ref HEAD` per repository | `git clone` each `remote` into its `path` from the config |

### Orca settings

The settings the human sets in the Orca app; nothing sets them for you. The config records three of them as
`orca.chat_ui`, `orca.agent_sleep` and `orca.agent_dashboard`. Since Orca 1.4.313 Settings groups its pages under
Agents, Connections, Workspace and App. The labels and places below are the English strings of the Orca 1.4.316
app, read from its bundle and not checked on screen; a place marked `(unverified)` was not found there.

- **Chat UI.** Ideas and the Tech-lead run as chats. Since Orca 1.4.246 the Chat UI is out of Experimental and has
  no switch to turn on: a Chat or CLI choice per agent in Settings → Agents picks which surface each agent opens
  `(unverified)`, and `orca agent launch --surface chat` opens a chat for that launch whatever it says
  (`orca agent launch --help`). The chat settings below are in Settings → Agents → Chat & voice, section "Chat UI".
- **"Stop idle agents after": Never.** Ideas and the Tech-lead wait idle for mail, so Orca must not stop their
  process ([gotchas](./gotchas.md#the-chat-ui-stops-an-idle-chat)). The setting exists since Orca 1.4.249.
- **"Put idle agents to sleep" off** (Settings → App → Experimental; Orca calls it agent sleep, and it is still
  there in 1.4.316). Ideas and the Tech-lead wait idle for mail; whether mail wakes a slept agent is `(unverified)`
  here ([gotchas](./gotchas.md#agent-sleep-must-stay-off)).
- **"Agent Dashboard" on** (Settings → App → Experimental), for the human: it shows the agents that need input, such
  as pending permission prompts.
- **"Resume running chats on restart" on.** After a crash, a restart or a reboot, Orca resumes the supervised
  workers it cut (Orca 1.4.268 and later), and the tech lead relaunches only the ones it did not resume
  ([reboot](./reboot.md#reconcile-what-is-alive)). With it off, every worker cut by a crash or a reboot needs a
  manual relaunch.
- **"Update behavior": Off or Check, never Install** (Settings → General). Since Orca 1.4.287 it has three modes:
  Off makes no background check, Check tells you when an update is ready, and Install downloads eligible updates
  and restarts Orca to install them. An existing install starts on Check (stablyai/orca PR #53707). The team is
  validated on one Orca version ([README](../README.md#prerequisites)); update Orca on purpose, then check the
  docs against the new release.
- **"Agent CLI updates": Off or "Update reminder", not "Auto-update"** (Settings → Agents; since Orca 1.4.287, and
  since 1.4.309 Orca checks for CLI updates on its own). "Auto-update" updates supported agent CLIs between
  sessions, which can move `agy` or OpenCode off the versions [providers](./providers.md) was checked on. Update an
  agent CLI on purpose, then re-check its provider entries.
- **The agents' permissions are known.** Settings → Agents → Permissions sets what agents may do without asking:
  "Approve for me", "Full access", or each agent's own settings. Orca also passes an agent's default args to every
  worker of it; when Claude's hold `--dangerously-skip-permissions`, Claude workers never prompt and the brief is the
  only limit ([gotchas](./gotchas.md#orca-passes-its-default-args-to-every-worker)). A chat worker starts with the
  permission of the coordinator chat that started it, capped by its own agent's Permissions row: a Tech-lead chat
  in Full access gives its Claude chat workers Full access
  ([gotchas](./gotchas.md#a-chat-worker-starts-with-its-coordinator-chats-permission)).
- **On Orca 1.4.259 or later, two opt-ins stay off.** "Let coordinators approve worker permissions" (Settings →
  Agents → Orchestration): here only a person allows a worker's permission prompt. Workspace Cleanup rules for the
  team's repositories (Settings → Workspace → Workspaces & input): they remove released worker workspaces, while
  the tech lead removes a feature's worktrees only after checking they are clean.

### Claude Code settings

Model and effort per role come from `models` in the config and are passed at launch. A chat launched with no
`--effort` takes its effort from `~/.claude/settings.json`, and a chat Orca has saved an effort for relaunches with
that one ([gotchas](./gotchas.md#a-chat-relaunches-with-its-saved-effort)). Whether interactive sessions run in auto
mode (`permissions.defaultMode`) is the product owner's choice; no agent changes it.

### If your agents load global instructions or plugins

The team needs no tool beyond the prerequisites. When the agents on the machine load global instructions or
plugins of their own:

- **The brief wins.** Inside an Orca dispatch, the worker's brief takes precedence over any global instruction or
  plugin: questions go through `orca orchestration ask`, the base branch is the one the brief names, and the team's
  memory process applies.
- **Keep tool state out of commits.** Files a tool writes into a clone for its own bookkeeping never go into a
  commit.
- **List such folders in `.git/info/exclude`.** The file is local to the clone and outside the repository's history:

```bash
printf '%s\n' '<tool folder>/' >> <repo path>/.git/info/exclude
```

### Engram

Engram is the shared memory of both chats. Every Engram call passes the project key `memory.engram_project`
explicitly, because Engram otherwise detects the project from the caller's directory, and a worker in another
repository would save elsewhere. Engram refuses an explicit project it holds no observation of, so the installing
chat creates it once ([memory](../agents/README.md#memory)). Topic keys start with `memory.topic_prefix`; the topics the cards name are
defaults, and a team may lay them out differently.

Install Engram as [its own README](https://github.com/Gentleman-Programming/engram#readme) says, then register it
as Claude Code's MCP server and check it:

```bash
claude mcp add -s user engram -- engram mcp --tools=agent
claude mcp list | grep engram      # → engram: ... ✔ Connected
```

The `claude mcp add` line follows `claude mcp add --help`; its exact form is `(unverified)`.

**The memory does not travel by itself.** Engram keeps its store on the machine (`~/.engram` unless
`ENGRAM_DATA_DIR` says otherwise). To carry a project to another machine:

```bash
engram export <file> --project <engram project>   # on the old machine
engram import <file>                              # on the new machine
engram projects list                              # → the project, with the same observation count
```

The export holds the memory content: carry it out of band, and never commit it or leave it in a repository, a
worktree or `/tmp`. **Without a transfer, the new machine starts with empty memory**, which is a working state: the
hub repository is the source of truth for rules and decisions, and Engram only adds history. Run ids are never read
from Engram: each coordinator keeps its own in its run-id file.

### Credentials

Every worker inherits the environment Orca was started with, and an agent that runs `env` sends what it prints to
its model provider ([gotchas](./gotchas.md#every-worker-inherits-orcas-environment)). So no credential lives in the
global environment:

- **No global exports.** A shell profile does not export a `GITHUB_TOKEN`, a `<PROVIDER>_API_KEY` or any other
  secret.
- **Each tool's own auth store.** `gh auth login`, Claude Code's login and each agent's own sign-in keep their
  credentials in a store of its own.
- **A file the config references.** A config that needs a key points to a file instead of holding the value, such
  as OpenCode's `{file:<absolute path>}`. The file is `chmod 600`, outside every repository.
- **A secret store**, such as the OS keychain, for anything a tool reads at run time.

## Building the tree

### One team clone for every stack

One clone of this repository, the **runtime clone**, serves every stack on the machine. The rules are the same for
every stack; what is stack-specific lives in each stack's config file, in that stack's hub repository. Every team
runs from the runtime clone: its env file names it as `TEAM_REPO`, the chats read their role cards and templates
there, and the monitors run its scripts.

- **Keep it on the main branch, and never develop in it.** An edit or another branch there changes what every
  running team reads.
- **Develop in another clone or in a git worktree**, such as `git -C <team repo> worktree add <path> -b <branch>`.
- **Update it between features**, with `git -C <team repo> pull --ff-only`, because a pull changes the rules of
  every running team at once. When the pull changes `tools/`, each Tech-lead restarts its monitors with the
  [start lines](../tools/README.md#start).

#### Moving a stack to the shared clone

A stack installed in a clone of its own, `<old clone>`, keeps its config there, at `<old clone>/config/stack.yaml`,
and its env files name that clone as `TEAM_REPO`. To move it to the runtime clone, `<team repo>`:

1. **Move its config into the hub repository**, to `<hub path>/agents/stack.yaml` or another path the human picks.
   When the old `config/stack.yaml` is a symbolic link, the file it points to is the config: keep that file.
2. **Regenerate `stack.env`** of every team of the stack: ask its Ideas or its Tech-lead to follow
   [Writing the env file](../tools/README.md#writing-the-env-file) in the runtime clone, with `<team repo>` as the
   new `TEAM_REPO` and the moved file as `STACK_CONFIG_FILE`. The read-back shows both.
3. **Restart the monitors:** the Tech-lead of each team runs the [start lines](../tools/README.md#start), which now
   start the runtime clone's scripts.
4. **Write the resume prompts again**, `<ideas dir>/resume-prompt.txt` and `<tech-lead dir>/resume-prompt.txt`, with
   `<team repo>` in place of the old clone: they name the role cards and checklists by path ([reboot](./reboot.md)).

The old clone then serves no team: keep it to develop in, or remove it.

### The config and the env file

The stack's config file describes the stack ([README, Configuring the stack](../README.md#configuring-the-stack)). It
may live anywhere: by default in the hub repository, at `<hub path>/agents/stack.yaml`; `<team repo>/config/stack.yaml`
keeps working. The installing chat asks the human for its path, and when there is no config yet, builds it with the
human from [`config/stack.example.yaml`](../config/stack.example.yaml), one question at a time. Then it reads the
config itself, with no YAML parser, validates it and writes `<team dir>/stack.env`, with every value a
bash step needs: the config file's own path (`STACK_CONFIG_FILE`, which every later rewrite reads), the hub path
and main branch, every repository, the two run-id file paths, the durable folders,
the monitor settings and the model and effort per role
([Writing the env file](../tools/README.md#writing-the-env-file)). The monitors, the bootstrap and both
after-start checklists source it; no bash step reads the YAML.

### Project documentation and PRDs

The team writes two kinds of document, and keeps them apart:

- **The PRD is not project documentation.** It is Ideas' internal hand-off to the Tech-lead, one `<slug>.md` per
  feature in `PRDS_DIR`. For a new stack, the installing chat sets `stack.prds_dir` to the stack's folder,
  `~/.local/share/<stack.id>/prd`, outside every repository. A stack without `stack.prds_dir`, such as one installed
  before it, keeps its PRDs in the hub, in `hub.prds_dir`.
- **The project's documentation** is what the team writes into the hub repository for the people of the project.
  The config's `hub` keys say where each document lives. Before the installing chat writes them, it inspects the hub
  repository: the documentation rules in its `AGENTS.md` or `CLAUDE.md`, its `docs/` tree, and every document of the
  table below it finds. It shows you how it maps each key to what exists, and the repository always wins
  ([bootstrap step 2](../BOOTSTRAP_PROMPT.md#step-2-the-config)).

Only a hub with no documentation convention gets the team's numbered layout:

| Document | Written by, when | Key | Numbered layout | Template |
| --- | --- | --- | --- | --- |
| Strategy | Ideas, on the first feature, then kept current | `strategy_file` | `docs/01-strategy/strategy.md` | [strategy](../agents/templates/strategy.md) |
| Scope | Ideas, on the first feature, then kept current | `scope_file` | `docs/01-strategy/scope.md` | [scope](../agents/templates/scope.md) |
| Backlog, by origin, with a suggested classification | The Tech-lead, its only writer, at the close of every feature | `backlog_file` | `docs/01-strategy/backlog.md` | [backlog](../agents/templates/backlog.md) |
| Architecture decisions, ADR-001 to ADR-n in one file | The Tech-lead, one entry per architecture decision | `decisions_file` | `docs/01-strategy/architecture-decisions.md` | [architecture decisions](../agents/templates/architecture-decisions.md) |
| Discovery notes | Ideas, when it researches | `discovery_dir` | `docs/02-discovery/<YYYY-MM-DD>-<topic>.md` | [discovery](../agents/templates/discovery.md) |
| Requirements: epics `E-nn` with functional requirements and business rules | Ideas, every feature, from its PRD | `requirements_dir` | `docs/03-requirements/<phase or feature>/requirements.md` | [requirements](../agents/templates/requirements.md) |
| Use cases `UC-nn` | Ideas, every feature, from its PRD | `requirements_dir` | `docs/03-requirements/<phase or feature>/use-cases.md` | [use cases](../agents/templates/use-cases.md) |
| User stories: narrative flows, then atomic `HU-nn` | Ideas, every feature, from its PRD | `requirements_dir` | `docs/03-requirements/<phase or feature>/user-stories.md` | [user stories](../agents/templates/user-stories.md) |
| Architecture design: data models, diagrams | The Tech-lead, for a feature with a data model or an architecture design | `design_dir` | `docs/04-architecture-design/` | [architecture design](../agents/templates/architecture-design.md) |
| Client material | People only: the agents read it and never write it | `client_material_dir` | `docs/05-client-material/` | None |
| Open questions to the product owner, `P-NNN` | Ideas, when a question stays open | `open_questions_file` | `docs/06-preguntas-abiertas.md` | [open questions](../agents/templates/open-questions.md) |

- **No empty folders.** No folder exists before its first document: its writer creates it with that document.
- **Where it is committed.** Ideas writes on the feature's hub branch, which becomes the hub's `<target branch>`
  ([Ideas card](../agents/roles/ideas/SKILL.md#prd-and-branch)). The Tech-lead writes the backlog, the decisions
  and the design as hub notes ([Tech-lead card](../agents/roles/tech-lead/SKILL.md#project-documentation)). Every
  document is in `language.artifacts`.
- **Keys.** An agent skips a document whose key is unset. `decisions_file` keeps every decision in one file and
  `decisions_dir` one file per decision; when both are set, `decisions_file` wins. A stack installed before these
  keys keeps its paths: the defaults of `prds_dir`, `decisions_dir` and `backlog_file` do not change.

### Durable folders

Briefs, messages and reports never live under `/tmp`: a reboot clears it, and a worker whose brief is gone receives
only the bare path as its spec. Everything local to the team lives in one tree, with the env-file key of each
folder. The default team's tree is the stack's own; a named team's is `teams/<team id>/` inside it, with the same
layout ([several teams](#several-teams-on-one-stack)):

```
~/.local/share/<stack.id>/    STACK_DIR
├── stack.env                 STACK_ENV_FILE
├── ideas/                    IDEAS_DIR: run-id.txt, resume-prompt.txt, briefs/
├── tech-lead/                TECH_LEAD_DIR: run-id.txt, resume-prompt.txt, handshake-ok.txt, conventions.txt,
│                             briefs/, reports/, pr-bodies/
├── monitors/                 MONITOR_DIR: state and logs of both monitors
├── bootstrap/                BOOTSTRAP_DIR: the installing chat's files
├── prd/                      PRDS_DIR of a new stack: one PRD per feature, shared by every team of the stack
└── teams/<team id>/          TEAM_DIR of a named team: its own stack.env, ideas/, tech-lead/, monitors/, bootstrap/
```

The installing chat creates the folders in
[bootstrap step 5](../BOOTSTRAP_PROMPT.md#step-5-create-the-durable-folders-the-engram-project-and-the-two-hub-worktrees);
the monitors create `monitors/` themselves, and Ideas creates `prd/` with its first PRD. The PRDs live in no
repository: copy the folder if you want them kept elsewhere.

| Path | Owner | Holds |
| --- | --- | --- |
| `<ideas dir>/briefs/` | Ideas | Specs and messages Ideas sends to the Tech-lead |
| `<ideas dir>/run-id.txt`, `<tech-lead dir>/run-id.txt` | each coordinator | Its own Run id, only the id, on one line. The peer and the monitors read it on every send |
| `<ideas dir>/resume-prompt.txt`, `<tech-lead dir>/resume-prompt.txt` | the installing chat | The prompt the human pastes to resume a chat ([reboot](./reboot.md)) |
| `<tech-lead dir>/handshake-ok.txt` | Tech-lead | Ideas' Run id, written when Ideas answers the first handshake |
| `<tech-lead dir>/briefs/` | Tech-lead | One brief per worker and the messages it sends to Ideas |
| `<tech-lead dir>/reports/` | Tech-lead | Reports it keeps |
| `<tech-lead dir>/pr-bodies/` | Tech-lead | PR bodies passed to `gh pr create --body-file` |
| `<tech-lead dir>/branches.txt` | Tech-lead | The team's integration branches, when the PR monitor filters by team ([teams](../tools/README.md#teams)) |
| `<team dir>/stack.env`, `<tech-lead dir>/conventions.txt` | the chat that writes the env file | The env file and the conventions file ([Writing the env file](../tools/README.md#writing-the-env-file)) |
| `<team dir>/monitors/` | the monitors | Their state and logs ([`tools/README.md`](../tools/README.md#logs-and-state)) |
| `<team dir>/bootstrap/` | the installing chat | Its prompts and the worktree paths; it holds no secret |
| `<prds dir>`, `~/.local/share/<stack.id>/prd/` for a new stack | Ideas | One PRD per feature, `<slug>.md`: Ideas' hand-off to the Tech-lead ([PRDs](#project-documentation-and-prds)) |

### Register the repositories

Register every repository of the config in Orca. Workers resolve `--repo path:<repo path>` only against registered
repositories:

```bash
orca repo add --path <absolute path> --json      # once per repository
orca repo list --json
```

Expected: the list holds every repository path of the config.

### The two hub worktrees

The Ideas worktree is top-level. `--no-parent` matters: run from inside an Orca chat, `worktree create` otherwise
uses the parent it infers from the current context (`orca worktree create --help`).

```bash
orca worktree create --repo path:<hub path> --name <ideas worktree name> --base-branch <hub main branch> --no-parent --json
orca worktree create --repo path:<hub path> --name <tech-lead worktree name> --parent-worktree path:<ideas worktree> --base-branch <hub main branch> --json
orca worktree list --repo path:<hub path> --json
```

Expected: the Tech-lead's worktree lists the Ideas worktree as its parent. The default team's are named "Ideas"
and "Tech-lead"; a named team's carry its id, such as "Ideas-billing". Orca chooses where a worktree lives, which need not be next to
the hub clone: read each absolute path from the `--json` output instead of assuming it.

### The two chats and their Runs

The installing chat launches each coordinator as a fresh chat in its worktree. The `--prompt` is the chat's first
message; it names the role card and the after-start checklist to run as a FIRST START:

```bash
orca agent launch --agent claude --surface chat --worktree path:<ideas worktree> --model <model> --effort <effort> --prompt "$(cat <first prompt file>)" --json
```

Expected: the result reports a chat (`outcome.kind`), and a chat tab appears in the worktree. `--surface chat` is
refused when Orca can tell that the agent cannot open as a chat there; when support cannot be checked, the launch
may fall back to a terminal, and `receipt.detail` says so (`orca agent launch --help`).

**First-start order.** Ideas starts first: it creates its Run, writes its run-id file, and ends its turn waiting
for the handshake. Then the Tech-lead starts, creates its Run, writes its run-id file, and sends `[Tech-lead] ready`
to Ideas' Run. Ideas answers `[From Ideas] handshake received`, and the Tech-lead records the confirmation in
`<tech-lead dir>/handshake-ok.txt`, which the installing chat reads. On a first start the identity step of each
checklist is skipped: there is no prior session.

Each coordinator creates its own Run **from its own chat**, never from a subagent or another chat:

```bash
orca orchestration run-current --json | jq -r '.result.runId // empty'
orca orchestration run-create --objective "<objective>" --json
orca orchestration run-current --json | jq -r '.result.runId' > <ideas dir>/run-id.txt   # or <tech-lead dir>/run-id.txt
```

The first line checks for a Run already bound to this chat (empty when none: `.result.runId` is missing or `null`).
On a RESUME, when it shows none or another id and the run-id file holds one, the chat first takes that Run back
with `orca orchestration run-use --id "$(cat <run-id file>)" --json`, so the workers and peers still mailing it keep
reaching the chat, and creates one only when that is refused
([gotchas](./gotchas.md#a-run-is-bound-to-the-session-that-created-it)). Expected: the run-id file holds only the id,
on one line. On Orca 1.4.246 `run-current --json` returns `{"ok":true,"result":{"runId":"run_…","objective":"…"}}`.

### Workers

The Tech-lead starts one worker per work unit, from its own chat and under its Run, from a brief file in its durable
folder:

```bash
test -s <tech-lead dir>/briefs/<brief>.md
orca orchestration worker-start \
  --spec "Your brief is the file <absolute brief path>. Read it whole first and follow it exactly." \
  --task-title "<title>" --worktree new-child --name <worktree name> --repo path:<repo path> --base-branch <ref> \
  --agent claude --model <model> --effort <effort> --json
```

- The model and effort come from the seniority the Tech-lead picks: `models.senior`, `models.mid` or
  `models.junior` in the config.
- The brief follows [`agents/templates/brief.md`](../agents/templates/brief.md): it carries the team's
  `conventions:` and ends with the team conventions. Write its path in full in `--spec`.
- `--base-branch` is the brief's `<target branch>`, from the [delivery model](./delivery-model.md): by default the
  feature's integration branch.
- Expected: JSON with the task and dispatch ids. The workers' mail arrives in the Tech-lead's Run mailbox, the same
  one Ideas writes to.
- To reuse a worktree for a correction or a follow-up after `worker_done`, while the unit's PR is open:
  `--worktree path:<absolute path>` with no `--name`, `--repo` or `--base-branch`. Once the PR merges, the
  Tech-lead closes the worker and removes the worktree; a later correction is a new unit on a fresh worktree.
- A worker keeps its scratch files outside every repository, and deletes them after use.

### Other providers (optional)

Every worker is Claude unless the config's optional `providers:` section lists another agent, such as Antigravity
or OpenCode v2, for some task kinds. Each one needs its own setup, HUMAN steps included, and a passed smoke test
before its first unit: [providers](./providers.md). Skip this step for a Claude-only team.

The example config lists four providers as an illustration, in preference order: Gemini Helium through agy for
`explore`, `docs-draft` and `mechanical`; Gemini Neon for `senior` units, only when needed; OpenCode v2 as the
fallback for `mechanical`; MiniMax M4 on OpenCode for `ui-fix`, a UI bug reported with a screenshot. Keep an entry
only after that provider's setup and smoke test; otherwise write `providers: []`.

### The monitors

The Tech-lead's two long-lived scripts run in detached tmux sessions on their own tmux socket (`tmux -L <tmux prefix>`),
inside a systemd user scope, so they survive its process and any `tmux kill-server` on the default socket:

- the **PR monitor** polls `gh` for every repository of the config and sends one `[PR monitor] ...` message per
  poll with every change (new PR, state, review, comments);
- the **worker watch** reads the newest rows of each live worker and sends `[Worker watch] ...` for a worker
  stopped on a usage-limit error, or one it cannot read. Permission prompts and stops without `worker_done` reach
  the Tech-lead as Orca's own `escalation` messages ([Tech-lead, Run](../agents/roles/tech-lead/SKILL.md#run)).

Both send to the Tech-lead's Run, reading its id from the run-id file on every send, so a new Run needs no restart.
The Tech-lead starts them from its own chat, on its first start and on every resume, so they send under its Orca
identity ([gotchas](./gotchas.md#a-tmux-session-sends-under-the-identity-it-was-started-with)); the installing chat
only checks them. Install, start, stop and log
locations are in [`tools/README.md`](../tools/README.md). Expected: `tmux -L <tmux prefix> ls` lists `<tmux prefix>-pr-monitor` and
`<tmux prefix>-worker-watch`, and an alive check arrives in the Tech-lead's mailbox.

### Several teams on one stack

Each team is a pair of chats, Ideas and a Tech-lead, with its own Runs, monitors, durable folders and backlog, so two
large features that differ do not share one product-owner queue or one Tech-lead context. A team is installed with
the [bootstrap](../BOOTSTRAP_PROMPT.md#step-2-the-config), which asks for its `<team id>`; the first team is the
default one, with an empty id.

| Per team | Shared by every team of the stack |
| --- | --- |
| `TEAM_DIR` and everything in it: env file, run-id files, briefs, reports, monitor state | The config file (`STACK_CONFIG_FILE`), models, conventions, languages |
| The two hub worktrees, `Ideas-<team id>` and `Tech-lead-<team id>` | The hub repository and its documentation, except the backlog; the PRD folder `PRDS_DIR` |
| The Runs, the workers and their worktrees | The repositories of the stack and their clones |
| The monitor sessions `<stack.id>-<team id>-*` and the PR branches file | The `gh` account the PR monitor polls with |
| The backlog file, `BACKLOG-<team id>.md` by default, the inventory topic and Ideas' status topic | The Engram project and every role lesson |

- **Two teams never work on the same feature.** A feature belongs to the team whose Ideas wrote its PRD. When two
  features touch the same repository, each team's Tech-lead works on its own integration branch; a change one team
  needs from the other goes to the product owner, who carries it between the two Ideas chats.
- **Local resources are not split.** Worktrees isolate files, not ports, databases or containers. Each Tech-lead
  records what it starts in its inventory; before starting a service, check that the port is free.
- **The PR monitor filters by branch.** Every team's monitor polls the same `gh` account, so a team that is not
  alone keeps its branches file ([teams](../tools/README.md#teams)).

## The mailbox protocol

Ideas and the Tech-lead are both chats. Each one:

- is the top-level coordinator of its own Run;
- keeps its Run id in its run-id file, and reads the peer's id from the peer's file on every send, because it
  changes when the peer creates a new Run;
- sends with a subject prefix: `[From Ideas]` (or `[From Ideas, product owner's decision]`) from Ideas,
  `[Tech-lead]` from the Tech-lead.

Nobody types into another agent's chat or terminal
([gotchas](./gotchas.md#typing-into-another-agent-overwrites-the-humans-input)).

### Receiving

Each chat receives its mail by [the mailbox rule](../agents/README.md#the-mailbox-rule).

### Sending

Write the body to a file first, in the sender's durable folder; long instructions go in a spec file the message
points to. Then:

```bash
orca orchestration send --to "run:$(cat <peer run-id file>)" --type status \
  --subject "[From Ideas] <subject>" --body "$(cat <file>)"
```

Expected: the CLI answers with the message id. The file keeps the shell from expanding the body
([gotchas](./gotchas.md#shell-expansion-inside-messages)).

### Who asks whom

- The Tech-lead never asks the product owner directly. Product questions go to Ideas.
- Ideas brings the product owner one concrete decision at a time: the options, the tradeoffs and a recommendation.
- A technical choice the Tech-lead can take, it takes and reports. A reversible choice is assumed and reported.
- Every message about a PR says where it goes, in the wording of the
  [template defaults](../agents/README.md#template-defaults).

### Workers → Tech-lead

Workers reach the Tech-lead only through its Run, with `worker_done`, `ask` and `escalation`; since Orca 1.4.246
they send no heartbeats. The Tech-lead answers a question with
`orca orchestration reply --id <msg-id> --body "$(cat <file>)"` and sends a note with
`orca orchestration send --to dispatch:<dispatch-id> ...`. After
`worker_done` the dispatch is complete; release its terminal with
`orca orchestration worker-release --dispatch <dispatch-id>`.

## What Ideas does

The rules are in the [Ideas card](../agents/roles/ideas/SKILL.md). In short:

- refines a request into a PRD from [`agents/templates/prd.md`](../agents/templates/prd.md), its internal hand-off
  to the Tech-lead, in `PRDS_DIR`: for a new stack the stack's folder, outside every repository;
- writes the project's documentation in the hub, where the `hub` keys say: the strategy and the scope on the first
  feature of a hub that lacks them, kept current; the requirements, use cases and user stories of every feature,
  from its PRD; discovery notes when it researches; the open questions to the product owner
  ([project documentation](#project-documentation-and-prds));
- reads the PRDs and the project's documentation before asking anything, including the architecture decisions, the
  design and the backlog, which the Tech-lead writes;
- quotes the product owner verbatim in the PRD's decision log;
- researches with its own Claude subagents, read-only;
- hands the PRD to the Tech-lead through the Tech-lead's Run, and never executes product work itself;
- on a resume, wakes the Tech-lead with a message that carries a token the Tech-lead echoes back
  ([reboot](./reboot.md));
- saves the product owner's decisions to Engram.

## What the Tech-lead keeps doing

The rules are in the [Tech-lead card](../agents/roles/tech-lead/SKILL.md) and
[`agents/README.md`](../agents/README.md). The behaviours that persist:

- **Monitors.** On a merge, a review or a comment, the Tech-lead acts on its own: fixes review comments in a unit PR,
  replies to every comment, removes merged worktrees, and reports to Ideas. Each pending permission prompt is
  reported to Ideas at once, with the exact command and its read on whether it is safe.
- **Inventory** in Engram (by default the topic `<inventory topic>`): its standing Run (id and
  objective), and every worktree, worker, tmux session and path it opens, with where it lives, why, and when it is
  removed. Each worker and its worktree are closed when the unit's PR merges, or, for a review or QA worker, when
  its report arrives.
- **Conventions.** Every brief carries the config's `conventions:` list; a new project starts with none.
- **Project documentation.** The backlog, one ADR entry per architecture decision, and the design of a feature with
  a data model or an architecture design, where the `hub` keys say
  ([project documentation](#project-documentation-and-prds)).
- **Merges** follow the [delivery model](./delivery-model.md): by default the Tech-lead merges work units into
  integration branches once their checks pass, and only the product owner merges into a main branch.

## A feature end to end

The default workflow; the [delivery model](./delivery-model.md) explains it and the `delivery:` keys that change it.

1. **PRD and requirements.** Ideas writes the PRD in `PRDS_DIR`, then the feature's requirements, use cases and
   user stories in the hub, and hands the PRD over.
2. **Contract**, for a wide feature: a reader worker writes the contract with file ownership. Before this, the
   Tech-lead fetches every target repository and cuts the integration branches from the fresh main branch
   ([delivery model](./delivery-model.md#no-work-starts-on-a-stale-base)). Each architecture decision becomes an
   ADR entry, and a data model or an architecture design a document in `hub.design_dir`.
3. **Work units**, one worker and one worktree each, each a PR into its repository's integration branch. In
   parallel only under the conditions of the [delivery model](./delivery-model.md#the-team-and-its-lanes).
4. **Independent reviewer** ([card](../agents/roles/reviewer/SKILL.md)): per unit for every high-risk unit, with
   the correction rounds of the [template defaults](../agents/README.md#template-defaults) and a recheck of those
   blockers only. When no unit was high risk, one reviewer checks the integration branch before the integration
   PRs open.
5. **QA** ([card](../agents/roles/qa/SKILL.md)) when a screen or an API changed.
6. **Close.** The test plan for the product owner from
   [`agents/templates/test-plan.md`](../agents/templates/test-plan.md), and the backlog (`hub.backlog_file`)
   updated in the hub.
7. **Integration PRs**, one per repository. The product owner tests and merges. Each unit's worker and worktree
   were closed when the unit was done; the Tech-lead then closes whatever of the feature is still open.

## After a reboot

Follow [`docs/reboot.md`](./reboot.md).

## Uninstall

With the example stack `acme`. Steps marked **HUMAN** need the human in the Orca UI.

1. Kill the tmux sessions `acme-pr-monitor` and `acme-worker-watch` on the `acme` socket ([stop and restart](../tools/README.md#stop-and-restart)).
2. Close the chats: Ideas, the Tech-lead and any worker chat.
3. Remove the Ideas, Tech-lead and worker worktrees with
   `orca worktree rm --worktree path:<path> --force --delete-branch`, taking each
   path from `orca worktree list`. `--delete-branch` deletes a local branch Orca can prove is merged and keeps any
   other ([gotchas](./gotchas.md#orca-worktree-rm-keeps-the-branch)).
4. Remove `~/.local/share/acme/`, and with it the PRDs of `prd/`; copy them first if you want to keep them.
5. Optionally, only to drop the memory: `engram delete project <memory.engram_project> --hard`. Small 0-observation
   projects named after worktrees may also exist ([gotchas](./gotchas.md#engram-may-create-small-projects-named-after-worktrees)).
6. **HUMAN:** remove each repository from Orca's sidebar, because the minimum Orca version has no CLI command for it.
7. Runs cannot be deleted; the old ones stay in `orca orchestration run-list`.

To remove one named team only, follow steps 1 to 4 with that team's sessions (`acme-<team id>-pr-monitor` and
`acme-<team id>-worker-watch`), chats and worktrees, and remove `~/.local/share/acme/teams/<team id>/` instead of the
whole tree. The other teams, the config, the memory and the repositories stay.
