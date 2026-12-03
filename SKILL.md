---
name: qualia
description: "Curate robot datasets before training with Qualia. Upload LeRobot v2.1/v3 folders or ROS 2 MCAP sessions, or import a Hugging Face dataset at an exact commit. Qualia sorts the episodes into tasks and runs free automatic checks on every one (NaN values, stuck joints, jerk, noise, idle, joint limits, black frames, dropped frames); a paid VLM check reads each episode against its task. Keep or reject episodes, trim and split them, pin a version and download it as LeRobot v3, LeRobot v2.1 or MCAP, or as files for Physical Intelligence and Dream Labs. Drives the official qualia CLI and Python SDK with --json output."
version: 3.0.1
metadata:
  openclaw:
    emoji: "🤖"
    homepage: https://docs.qualia.dev
    requires:
      env:
        - QUALIA_API_KEY
        - QUALIA_BASE_URL
      bins:
        - qualia
    primaryEnv: QUALIA_API_KEY
    envVars:
      - name: QUALIA_API_KEY
        required: true
        description: Qualia API key from app.qualia.dev (Settings -> Account -> API keys). It acts as the person who made it. The free checks cost nothing; the VLM check is paid.
      - name: QUALIA_BASE_URL
        required: true
        description: "The API your account lives on: https://api.qualia.dev. The CLI's built-in default is a different host, so set it next to the key."
      - name: HF_TOKEN
        required: false
        description: Only for importing a private or gated Hugging Face dataset. Read from the environment, never passed on the command line.
    install:
      - id: uv
        kind: uv
        package: qualia-cli
        bins:
          - qualia
        label: Install the Qualia CLI (uv)
---

# Qualia

Curate robot data before training: upload it, let Qualia check every episode, rule on the episodes, pin a version, download it.

Training isn't available on plans yet. To request access, write to [support@qualia.dev](mailto:support@qualia.dev).

## Setup

### Install the skill

```bash
openclaw skills install qualia-skill
```

If `@fabbe1999/qualia-skill` or `fabbe1999/qualia-skill` fails, retry with the short slug `qualia-skill`. The skill loads as `qualia`, so its config key is `skills.entries.qualia`. Start a fresh agent turn after installing.

### Install the CLI

The skill drives the official `qualia` CLI (package `qualia-cli`, which installs the Python SDK `qualia-sdk` with it):

```bash
uv tool install qualia-cli
# or
pip install qualia-cli
```

The client and the platform negotiate the upload protocol exactly. If the platform turns the client away as the wrong version, install the version the docs name under [Installation](https://docs.qualia.dev/cli/overview.md) and keep that pin.

### Configure the key and the API

1. Sign in at [app.qualia.dev](https://app.qualia.dev).
2. Open **Settings**, then **Account** > **API keys**, click **New key**, then **Create key**. Copy it: it is shown once. Keys expire after 90 days by default.
3. Give the agent both variables:

```bash
export QUALIA_API_KEY="your-api-key"
export QUALIA_BASE_URL="https://api.qualia.dev"
```

Accounts live on `https://api.qualia.dev`, and the CLI's built-in default is another host, so always set `QUALIA_BASE_URL` with the key. Once `QUALIA_API_KEY` is set, the CLI ignores its config file, including a base URL stored there.

For OpenClaw, put both in `~/.openclaw/openclaw.json`:

```json5
{
  skills: {
    entries: {
      qualia: {
        enabled: true,
        env: {
          QUALIA_API_KEY: "your-api-key",
          QUALIA_BASE_URL: "https://api.qualia.dev"
        }
      }
    }
  }
}
```

A key acts as the person who made it, with their role, in their organization (or in some workspaces only, if it was made that way). No command needs an account id. Never print, log or echo the key.

## Verify your install

```bash
qualia version              # the CLI and SDK versions
qualia auth status          # the base URL and the key's scope; never prints the key
qualia auth whoami          # the account, workspace, person, role and scope the key acts as
```

## Machine-readable output

Pass `--json` to any command that shows data: stdout then carries JSON only. Parse stdout and branch on the exit code.

| Exit code | Meaning |
|---|---|
| 0 | Success |
| 1 | The command failed or was refused; the reason is on stderr |
| 2 | The command was used wrongly (bad arguments or options) |
| 3 | `dataset upload` only: the bytes are kept, but no episode could be derived |

## When someone asks you to clean up a dataset

Ask for what you need:

- **Where the data is:** a local folder (LeRobot v2.1, LeRobot v3, or ROS 2 MCAP sessions), or a Hugging Face dataset and its exact commit. Import one with `qualia dataset import-hf your-org/your-dataset <COMMIT_SHA> my-dataset --source-format lerobot_v3 --yes --json` (the 40-character commit, never a branch name).
- **What the robot should be doing**, if the dataset's task strings don't already say it. Qualia drafts a Task for each task it finds; a person can improve it.
- **What they want out:** which format to download, and whether to keep only the clean episodes.

Ask before spending or changing much:

- **The paid VLM check starts by itself.** On the platform default (`graph: on`) it follows preparation on every upload and reserves its whole estimate. Before the first upload, ask whether it may. If not, switch it off for the dataset right after the upload returns, before preparation ends: `qualia check policy-set <dataset> --graph off`.
- **A run you start is paid too.** Run `qualia check estimate` first, tell the user the number, and start the run only after they agree, capped with `--max-cost`.
- **Bulk rulings:** before a `keep` or `reject` with `--filter`, say how many episodes it matches and why. A keep closes the episode's open issues.
- **Never delete datasets** unless the user asks for exactly that.

## Reference: the official SDK and CLI skill

This part is Qualia's own agent skill for the SDK and CLI, as the platform ships it, with the docs links on docs.qualia.dev.

### SDK

Install: `pip install qualia-sdk` (or `uv add 'qualia-sdk>=0.8.0'`). If your deployment's docs
name a version, install that one.

```python
from qualia import Qualia

client = Qualia(api_key="...")  # or set QUALIA_API_KEY env var
```

Find a dataset by its slug, the unique name a version cites as `<slug>:<tag>`:
`[ds] = client.datasets.list(filter='slug = "session-0412"').items`. A Task has no slug; find it by
name with `client.tasks.list(filter='display_name = "Pick the cup"')` (exact, and names are not
unique) or `filter='display_name : "cup"'` (case-insensitive substring). Task filters also take
`create_time`/`update_time` (`= < <= > >=`), joined with AND only; pass the same `filter=` with `cursor=`.

For available resources and methods, inspect the SDK source or refer to the docs:
- Online: https://docs.qualia.dev/sdk/overview
- Local: `python -c "import qualia; help(qualia.Qualia)"`

### CLI

Install (pick one):
- `uv tool install qualia-cli` — isolated install (recommended)
- `pip install qualia-cli`

If your deployment's docs name a version, install that one.

Auth: `qualia auth login` or pass `--token <KEY>` to any command.

For the full command reference, use `--help`:

```sh
qualia --help
qualia <command> --help       # e.g. qualia dataset upload --help
```

Or refer to the docs: https://docs.qualia.dev/cli/commands

### Curate a dataset before training

Upload, link your tasks, wait for the checks, read the verdicts, rule, pin, download. Each step and
its traps: https://docs.qualia.dev/global/guides/agents/

```sh
qualia dataset list --kind all --json    # your datasets: uploads, merged datasets and mixtures
qualia dataset upload ./data my-data --standalone --json > receipt.json   # .dataset_id
qualia task create pour.yaml --name "Pour coffee" --json     # a file with promptTemplate: and success:
qualia task publish <task>
qualia dataset assign-task -d <dataset> --task <task> --label "<task string>" --filter 'task = "<task string>"'
qualia dataset preparation <dataset>     # starts by itself after an upload; takes minutes
qualia check policy <dataset>            # is the paid check (graph) on? free checks run on every upload
qualia check runs --dataset <dataset> --json   # the runs that follow; whole names
qualia check estimate <dataset> --json | jq -r .credits   # the most a run may spend: a ceiling, not the price
qualia check run <dataset> --max-cost <credits> --wait       # your own run; cap it at the estimate
qualia dataset checks findings <dataset> --check graph.evaluate -n 1000 --json   # verdicts, passes too
qualia check findings <dataset> -n 1000 --json               # failures, with their moments
qualia dataset keep <dataset> <episode>... --reason "passed, nothing open"
qualia dataset reject <dataset> --filter 'open_issue_codes:"graph_outcome"' --reason "failed the check"
qualia dataset version-preview <dataset> --json > preview.json   # .preview.name
qualia dataset pin <dataset> 1.0 --preview <preview-name>
qualia dataset download <dataset>:1.0 ./out
qualia credit --json                     # the account's balance; no command prices one run
```

- The free checks (`heuristic`) run on every upload; no setting switches them off. `heuristic.nan`,
  and `heuristic.frozen` on a stuck joint, block a take; the others are notes. A new take is not
  kept while they run (open issue `checks_pending`). Where a deployment prepares uploads,
  preparation starts by itself (`preparation` answers `No prepare run` where it does not), and the
  paid VLM check (`graph`) follows it unless someone switched it off: `on` is the platform
  default, and `qualia check policy <dataset>` says which applies. Link your Tasks while
  preparation runs.
  Then wait for it and for the runs, with a limit (preparation takes 3 to 8 minutes, sometimes
  far more), or start your own capped run at once and, where the paid check is on, cancel the
  automatic paid one when it appears (`creator.agent` is `qds-scheduler`): it reserves its whole
  estimate again. The free checks' runs (`heuristic`, `creator.agent` `qds-free-checks`) start at
  the upload without waiting for preparation, and again within minutes of a Task change
  (`duration_bounds`, `end_stall`): a preparation that `SUCCEEDED`, or any link that moves an
  episode to another Task. `qualia dataset checks list` prints `Free checks: running` until all of
  that is done, then `Free checks: done` (`freeChecksPending` with `--json`,
  `free_checks_pending` in Python); a link queues its re-check before it returns. After your last
  link, wait for `done` and for every run to end. Where the paid check is on, also wait for a
  `qds-scheduler` `vlm` run (the fourth part of the run's name) made after preparation was queued:
  it can come minutes after the free checks are done. Expect no `vlm` run where no episode links a
  Task, or after preparation `NONE`.
- `assign-task` keeps each episode's own task label; only one with none takes the Task's name, and
  `--label` sets one label on them all.
- An episode with no `graph.evaluate` finding was never read by the VLM check; `state = KEPT` is
  not a verdict. `judged` is false until the episode has a ruling or a check read it against a
  published Task: `--filter 'judged = false'` lists those, and the episode table prints a kept one
  as `not checked`. A judged episode can still have failed: read its notes.
  A keep closes the episode's open issues, so keep by name only what passed. List episodes with
  `--filter 'child_count = 0'`: a take that was split is otherwise listed beside its pieces.
- A version takes the episodes kept by a person or a key (`--include kept` adds automatic keeps);
  until anyone has kept or rejected an episode, it takes every kept one. A pin of 0 episodes is refused.
  A mixture source added without `@…` on such an upload (no tag, nobody ruled) reads it at `head`;
  a mixture pin of 0 episodes is refused and names each source that brings in none.
  A LeRobot download carries `qds_episode_id` per episode, not the verdicts.

```python
import time

dataset = client.data.upload("./data", name="my-data", standalone=True)["dataset_id"]
task = client.tasks.create(
    "Pour coffee", draft={"promptTemplate": "...", "success": "..."}
)
client.tasks.publish(task.name)
client.episodes.assign_task(
    dataset, "<label>", filter='task = "<label>"', linked_task=task.name
)


def wait_until(done, seconds=1800):  # give every wait a limit
    deadline = time.monotonic() + seconds
    while not done():
        if time.monotonic() > deadline:
            raise TimeoutError("gave up waiting")
        time.sleep(20)


def settled(paid_since=None):
    """The free checks done, the paid run due after paid_since came, every run ended."""
    if client.checks.list(dataset, limit=1).free_checks_pending:
        return False
    runs = client.checks.list_runs(dataset=dataset).items
    paid = paid_since is None or any(
        r.name.split("/")[3] == "vlm"  # accounts/A/checks/KIND/runs/R
        and r.creator
        and r.creator.agent == "qds-scheduler"
        and r.create_time > paid_since
        for r in runs
    )
    return paid and all(r.state in ("SUCCEEDED", "FAILED") for r in runs)


# Whether the paid check follows by itself. Read it right after the upload: it is what
# the policy had at publication, and a later change does not move it.
policy = client.checks.automatic_policy(dataset)
prep = client.preparation.wait(dataset, timeout=1800)
paid = policy.graph_enabled and prep.state != "NONE"  # NONE: nothing prepares uploads
wait_until(lambda: settled(prep.create_time if paid else None))  # after the last link
if not paid:  # automatic video checks are off here: start one yourself
    estimate = client.checks.estimate(dataset)
    started = client.checks.run(dataset, max_cost=estimate.credits)
    client.checks.wait(started.check_runs[0])
verdicts = client.checks.list_findings(dataset, "graph.evaluate", limit=1000).items
fails = client.checks.findings(dataset, limit=1000).items  # issue.finding.moments
if passed:  # names from your table; an empty list is refused
    client.episodes.keep(dataset, passed, reason="passed, nothing open")
tag = client.versions.create(dataset, "1.0", preview=client.versions.preview(dataset))
client.data.download(f"{dataset}:1.0", "./out")
```

### Set up a handheld (UMI) dataset

Pick the robot, move the poses to the robot's TCP, then run the solver. A dataset has no solver of
its own: it follows its robot's, which is set on the robot. Picking a robot starts the resolve at the
TCP by itself, only when every arm of the robot has a TCP; the solver is pressed only when asked.

```sh
qualia dataset setup <dataset> --robot <robot> --wait
qualia dataset setup <dataset> --run-solver
qualia check reach-status <dataset>
```

```python
client.datasets.setup(dataset, robot=robot, wait=True)
client.datasets.setup(dataset, run_solver=True)
client.checks.reach_status(dataset)
```

### Robots and their grippers

A robot owns its gripper: attaching one copies it, so lining it up changes that robot only. To try
another gripper, copy the robot with that gripper.

```sh
qualia robot create "Lab arm" --type franka_fr3
qualia robot import <robot> lab_arm.urdf
qualia robot gripper attach <robot> --copy-from <gripper-or-robot>
qualia robot gripper mount <robot> -m left:left_hand:0,0,0.02
qualia robot gripper jaw <robot> --joint '{side}_finger_joint' --open 0.04 --shut 0
qualia robot copy <robot> --name "Lab arm, parallel gripper" --gripper <other-gripper>
```

```python
robot = client.robots.create("Lab arm", "franka_fr3")
client.robots.import_model(robot.name, "lab_arm.urdf")  # .urdf, .zip or a directory
# a gripper design or another robot's own gripper
client.robots.attach_gripper(robot.name, copy_from=handheld.name)
client.robots.set_mounts(
    robot.name, [client.robots.mount("left", "left_hand", xyz=[0, 0, 0.02])]
)
client.robots.set_jaw(robot.name, "{side}_finger_joint", open=0.04, shut=0.0)
other = client.robots.copy(robot.name, "Lab arm, parallel gripper", gripper=gripper.name)
```

### Curate episodes: edits are drafts

Trims, subtask spans and splits are drawn on each take's draft, as the episode studio draws them,
and never change the dataset: only a version published from a Publish preview holds them. Labels
(task, tags, outcome, ...) are still edited on the dataset. A take someone is editing in the studio
is left alone ("being edited by <name>").

`client.versions.create(upload, "1.0")` freezes and measures the takes kept by a
person, or every kept take until anyone has kept or rejected one (their saved
drawings included), then publishes exactly that selection.
Merged datasets work the same way. Unprocessable takes raise with names/reasons
unless `allow_left_out=True`; a later publication refusal still raises. Unmeasured
present windows are not omissions. `as_recorded=True` or `digest=` tags head and
leaves drawings out; mixtures always tag head, and a mixture's head of 0 episodes
is refused unless `allow_empty=True`. Do not combine head options,
`include` and `preview`, or pass a preview from another dataset.

For review, use `preview = client.versions.preview(upload, include=["kept", "flagged"])`,
page through `client.versions.preview_items(preview)` (typed analysis), then
`client.versions.create(upload, "1.0", preview=preview)`. It returns the actual
Version. `publish_preview(preview, "1.0")` returns VersionPreview for either wait
mode; `.version` names the tag. `get_preview`, `list_previews` and `discard_preview`
manage frozen work. Waits default to 30 minutes; `timeout=` bounds them. For async
control use `preview(wait=False)` and `publish_preview(wait=False)`, then poll;
`create(wait=False)` cannot orchestrate preview publication. Supply the same
`request_id` when retrying one create: its mutation stages retain distinct stable
IDs. These helpers require the server's VersionPreview API; no fallback tags head.

The CLI follows the same default and explicit selection contract:

```sh
qualia dataset version-preview <dataset> --include kept --include flagged
qualia dataset version-preview <dataset> --json  # full preview and all paged items/analysis
qualia dataset pin <dataset> 1.0 --preview <preview-name-or-id>
qualia dataset pin <dataset> 1.1 --include kept --allow-left-out
qualia dataset pin <dataset> recorded-1 --as-recorded
```

`--include` is repeatable; omit it for the SDK default. `--preview`, `--include`,
`--as-recorded` and `--digest` are mutually exclusive. `dataset version create`
accepts the same flags. Mixtures tag head and reject preview selection flags;
`pin DEFINITION_UUID` keeps definition pinning and accepts no publication flags.
`version-preview` reads every page before reporting per-metric count, mean,
p5/p50/p95 over finite current measured profiles, counting valid zeros. Duration
uses the window's end minus start; quantiles use floor(p*N), not interpolation.
Missing/old/unmeasured profiles contribute no metrics; pose vectors are not a
pose-MAD scalar. Publication omissions/refusals stay errors unless the initial
omissions were explicitly acknowledged; no automatic smaller publication follows.

```sh
qualia dataset trim <episode>... -d <upload> --start-at-first success   # drafted N; publish a version to apply
qualia dataset split <episode>... -d <upload> --cut-at success --dry-run
qualia dataset unsplit <episode> -d <upload>                            # discard a drawn split
qualia dataset unsplit -d <upload> --preparation                        # restore takes preparation split, one version
```

```python
# Each returned episode's .draft has piece_count and kept_seconds
batch = client.episodes.trim_to_markers(upload, ids, start_labels=["success"])
# Each split's .draft and .piece_count; no children until a version is published
split = client.episodes.split_at_markers(upload, ids, labels=["success"])
drafted = client.episodes.list(upload, drafted=True)  # takes with a draft
draft = client.episodes.get_draft(episode)  # the pieces drawn, or None
client.episodes.discard_draft(episode)
```

A call that edits labels and draws a trim or subtasks is sent as two requests, the drawing first;
they are not atomic together. A retry with the same `request_id` and the same arguments (after a
timeout) finishes it. When the labels are refused (a stale `etag`: ABORTED), the drawing is saved:
read the episode again and send the labels alone, with no trim or subtasks, under a new
`request_id`. The episode `etag` guards the labels; `draft_etag` guards the drawing.

## When things go wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Every call is refused as unauthenticated | The key is missing, expired or revoked, or `QUALIA_BASE_URL` is not `https://api.qualia.dev` | `qualia auth whoami`; set `QUALIA_BASE_URL` next to the key |
| The platform turns the client away as the wrong version | The CLI is a different generation than the platform | Install the version named under Installation in the docs |
| `check estimate` says no episode is linked | Preparation has not linked the episodes yet | `qualia dataset preparation <dataset> --wait` |
| A VLM run is refused for what it would spend | The account cannot cover the run's ceiling | Select fewer episodes with `--filter`, or ask the user to raise the plan or spend cap in the dashboard |
| Steps are refused on an upload | The upload was added to a merged dataset | Run the steps on the merged dataset, or upload with `--standalone` |

## What stays in the dashboard

Signing in and making keys, the plan, card and spend cap, buying credits (a key can only redeem a voucher), and creating or deleting an organization.

## Live docs

The commands above are the main path. For every command and option, and for the SDK and REST API:

- Agent guide: [docs.qualia.dev/global/guides/agents.md](https://docs.qualia.dev/global/guides/agents.md)
- Every CLI command: [docs.qualia.dev/cli/commands.md](https://docs.qualia.dev/cli/commands.md)
- Everything in one file: [docs.qualia.dev/llms-full.txt](https://docs.qualia.dev/llms-full.txt)
- Dashboard: [app.qualia.dev](https://app.qualia.dev)
